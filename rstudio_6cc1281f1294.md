6cc1281f1294
================
2026-06-17 15:51:58 UTC

- [Image info](#image-info)
  - [Platforms](#platforms)
- [Installed packages](#installed-packages)
  - [apt packages](#apt-packages)
  - [R packages](#r-packages)

*This report was generated from
[`309e66a`](https://github.com/rocker-org/rocker-versioned2/tree/309e66a377e2bf9d2e53446e118f4ecaaab3ce58),
and based on the amd64 architecture image.*

## Image info

| name | value |
|:---|:---|
| ImageID | `sha256:6cc1281f1294c5475459de6eb2a6a8247b3ad15b2b286b46c1e37798d3a82e4c` |
| RepoTags | `rocker/rstudio:4`, `rocker/rstudio:4.6`, `rocker/rstudio:4.6.0`, `rocker/rstudio:latest`, `ghcr.io/rocker-org/rstudio:4`, `ghcr.io/rocker-org/rstudio:4.6`, `ghcr.io/rocker-org/rstudio:4.6.0`, `ghcr.io/rocker-org/rstudio:latest` |
| RepoDigests | `rocker/rstudio@sha256:f64b727af0cb4958e6754854c681ffe6a4ee0968e26b4008b9ca7d31699df28d`, `ghcr.io/rocker-org/rstudio@sha256:f64b727af0cb4958e6754854c681ffe6a4ee0968e26b4008b9ca7d31699df28d` |
| ImageSource | <https://github.com/rocker-org/rocker-versioned2> |
| ImageRevision | 309e66a377e2bf9d2e53446e118f4ecaaab3ce58 |
| BaseImage | `docker.io/library/ubuntu:noble` |
| CreatedTime | 2026-06-17T14:29:24.182888125Z |
| Size | 2,555MB |
| Env | PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin, R_VERSION=4.6.0, R_HOME=/usr/local/lib/R, TZ=Etc/UTC, CRAN=<https://p3m.dev/cran/__linux__/noble/latest>, LANG=en_US.UTF-8, S6_VERSION=v2.1.0.2, RSTUDIO_VERSION=2026.05.1+225, DEFAULT_USER=rstudio |
| ExposedPorts | 8787/tcp |
| Entrypoint |  |
| Cmd | \["/init"\] |

You can install this image with a command with a RepoDigests, like the
following:

``` shell
docker pull rocker/rstudio@sha256:f64b727af0cb4958e6754854c681ffe6a4ee0968e26b4008b9ca7d31699df28d
```

### Platforms

The digests for each platform are as follows.

| platform | RepoDigests |
|:---|:---|
| linux/amd64 | `docker.io/rocker/rstudio@sha256:acfea177268b4354e4711ee0be9079ef8c25fd1a1632806254085c5083b82b60` |
| linux/arm64 | `docker.io/rocker/rstudio@sha256:88ae1615e6a7d5849a9c8eb027bd479c871b065db8ba1d9e91c99d7435779f4e` |
| linux/amd64 | `ghcr.io/rocker-org/rstudio@sha256:acfea177268b4354e4711ee0be9079ef8c25fd1a1632806254085c5083b82b60` |
| linux/arm64 | `ghcr.io/rocker-org/rstudio@sha256:88ae1615e6a7d5849a9c8eb027bd479c871b065db8ba1d9e91c99d7435779f4e` |

## Installed packages

### apt packages

| package                      | version                           |
|:-----------------------------|:----------------------------------|
| adduser                      | 3.137ubuntu1                      |
| apt                          | 2.8.3                             |
| base-files                   | 13ubuntu10.4                      |
| base-passwd                  | 3.6.3build1                       |
| bash                         | 5.2.21-2ubuntu4                   |
| bash-completion              | 1:2.11-8                          |
| binutils                     | 2.42-4ubuntu2.10                  |
| binutils-common              | 2.42-4ubuntu2.10                  |
| binutils-x86-64-linux-gnu    | 2.42-4ubuntu2.10                  |
| bsdutils                     | 1:2.39.3-9ubuntu6.5               |
| ca-certificates              | 20260601~24.04.1                  |
| coreutils                    | 9.4-3ubuntu6.2                    |
| cpp                          | 4:13.2.0-7ubuntu1                 |
| cpp-13                       | 13.3.0-6ubuntu2~24.04.1           |
| cpp-13-x86-64-linux-gnu      | 13.3.0-6ubuntu2~24.04.1           |
| cpp-x86-64-linux-gnu         | 4:13.2.0-7ubuntu1                 |
| dash                         | 0.5.12-6ubuntu5                   |
| debconf                      | 1.5.86ubuntu1                     |
| debianutils                  | 5.17build1                        |
| diffutils                    | 1:3.10-1build1                    |
| distro-info-data             | 0.60ubuntu0.6                     |
| dpkg                         | 1.22.6ubuntu6.6                   |
| e2fsprogs                    | 1.47.0-2.4~exp1ubuntu4.1          |
| file                         | 1:5.45-3build1                    |
| findutils                    | 4.9.0-5build1                     |
| fontconfig                   | 2.15.0-1.1ubuntu2                 |
| fontconfig-config            | 2.15.0-1.1ubuntu2                 |
| fonts-texgyre                | 20180621-6                        |
| fonts-urw-base35             | 20200910-8                        |
| g++                          | 4:13.2.0-7ubuntu1                 |
| g++-13                       | 13.3.0-6ubuntu2~24.04.1           |
| g++-13-x86-64-linux-gnu      | 13.3.0-6ubuntu2~24.04.1           |
| g++-x86-64-linux-gnu         | 4:13.2.0-7ubuntu1                 |
| gcc                          | 4:13.2.0-7ubuntu1                 |
| gcc-13                       | 13.3.0-6ubuntu2~24.04.1           |
| gcc-13-base                  | 13.3.0-6ubuntu2~24.04.1           |
| gcc-13-x86-64-linux-gnu      | 13.3.0-6ubuntu2~24.04.1           |
| gcc-14-base                  | 14.2.0-4ubuntu2~24.04.1           |
| gcc-x86-64-linux-gnu         | 4:13.2.0-7ubuntu1                 |
| gdebi-core                   | 0.9.5.7+nmu7                      |
| gfortran                     | 4:13.2.0-7ubuntu1                 |
| gfortran-13                  | 13.3.0-6ubuntu2~24.04.1           |
| gfortran-13-x86-64-linux-gnu | 13.3.0-6ubuntu2~24.04.1           |
| gfortran-x86-64-linux-gnu    | 4:13.2.0-7ubuntu1                 |
| git                          | 1:2.43.0-1ubuntu7.3               |
| git-man                      | 1:2.43.0-1ubuntu7.3               |
| gpgv                         | 2.4.4-2ubuntu17.4                 |
| grep                         | 3.11-4build1                      |
| gsfonts                      | 2:20200910-8                      |
| gzip                         | 1.12-1ubuntu3.1                   |
| hostname                     | 3.23+nmu2ubuntu2                  |
| init-system-helpers          | 1.66ubuntu1                       |
| libacl1                      | 2.3.2-1build1.1                   |
| libapparmor1                 | 4.0.1really4.0.1-0ubuntu0.24.04.7 |
| libapt-pkg6.0t64             | 2.8.3                             |
| libasan8                     | 14.2.0-4ubuntu2~24.04.1           |
| libassuan0                   | 2.5.6-1build1                     |
| libatomic1                   | 14.2.0-4ubuntu2~24.04.1           |
| libattr1                     | 1:2.5.2-1build1.1                 |
| libaudit-common              | 1:3.1.2-2.1build1.1               |
| libaudit1                    | 1:3.1.2-2.1build1.1               |
| libbinutils                  | 2.42-4ubuntu2.10                  |
| libblas-dev                  | 3.12.0-3build1.1                  |
| libblas3                     | 3.12.0-3build1.1                  |
| libblkid1                    | 2.39.3-9ubuntu6.5                 |
| libbrotli1                   | 1.1.0-2build2                     |
| libbsd0                      | 0.12.1-1build1.1                  |
| libbz2-1.0                   | 1.0.8-5.1build0.1                 |
| libbz2-ocaml                 | 0.8.0-1                           |
| libc-bin                     | 2.39-0ubuntu8.7                   |
| libc-dev-bin                 | 2.39-0ubuntu8.7                   |
| libc6                        | 2.39-0ubuntu8.7                   |
| libc6-dev                    | 2.39-0ubuntu8.7                   |
| libcairo2                    | 1.18.0-3build1                    |
| libcap-ng0                   | 0.8.4-2build2                     |
| libcap2                      | 1:2.66-5ubuntu2.4                 |
| libcc1-0                     | 14.2.0-4ubuntu2~24.04.1           |
| libclang-18-dev              | 1:18.1.3-1ubuntu1                 |
| libclang-common-18-dev       | 1:18.1.3-1ubuntu1                 |
| libclang-dev                 | 1:18.0-59~exp2                    |
| libclang1-18                 | 1:18.1.3-1ubuntu1                 |
| libcom-err2                  | 1.47.0-2.4~exp1ubuntu4.1          |
| libcrypt-dev                 | 1:4.4.36-4build1                  |
| libcrypt1                    | 1:4.4.36-4build1                  |
| libctf-nobfd0                | 2.42-4ubuntu2.10                  |
| libctf0                      | 2.42-4ubuntu2.10                  |
| libcurl3t64-gnutls           | 8.5.0-2ubuntu10.9                 |
| libcurl4t64                  | 8.5.0-2ubuntu10.9                 |
| libdatrie1                   | 0.2.13-3build1                    |
| libdb5.3t64                  | 5.3.28+dfsg2-7                    |
| libdebconfclient0            | 0.271ubuntu3                      |
| libdeflate0                  | 1.19-1build1.1                    |
| libdrm-amdgpu1               | 2.4.125-1ubuntu0.1~24.04.2        |
| libdrm-common                | 2.4.125-1ubuntu0.1~24.04.2        |
| libdrm-intel1                | 2.4.125-1ubuntu0.1~24.04.2        |
| libdrm2                      | 2.4.125-1ubuntu0.1~24.04.2        |
| libedit2                     | 3.1-20230828-1build1              |
| libelf1t64                   | 0.190-1.1ubuntu0.1                |
| liberror-perl                | 0.17029-2                         |
| libexpat1                    | 2.6.1-2ubuntu0.4                  |
| libext2fs2t64                | 1.47.0-2.4~exp1ubuntu4.1          |
| libffi8                      | 3.4.6-1build1                     |
| libfontconfig1               | 2.15.0-1.1ubuntu2                 |
| libfontenc1                  | 1:1.1.8-1build1                   |
| libfreetype6                 | 2.13.2+dfsg-1ubuntu0.1            |
| libfribidi0                  | 1.0.13-3build1                    |
| libgbm1                      | 25.2.8-0ubuntu0.24.04.2           |
| libgc1                       | 1:8.2.6-1build1                   |
| libgcc-13-dev                | 13.3.0-6ubuntu2~24.04.1           |
| libgcc-s1                    | 14.2.0-4ubuntu2~24.04.1           |
| libgcrypt20                  | 1.10.3-2build1                    |
| libgdbm-compat4t64           | 1.23-5.1build1                    |
| libgdbm6t64                  | 1.23-5.1build1                    |
| libgfortran-13-dev           | 13.3.0-6ubuntu2~24.04.1           |
| libgfortran5                 | 14.2.0-4ubuntu2~24.04.1           |
| libgl1                       | 1.7.0-1build1                     |
| libgl1-mesa-dri              | 25.2.8-0ubuntu0.24.04.2           |
| libglib2.0-0t64              | 2.80.0-6ubuntu3.8                 |
| libglib2.0-data              | 2.80.0-6ubuntu3.8                 |
| libglut3.12                  | 3.4.0-1build1                     |
| libglvnd0                    | 1.7.0-1build1                     |
| libglx-mesa0                 | 25.2.8-0ubuntu0.24.04.2           |
| libglx0                      | 1.7.0-1build1                     |
| libgmp10                     | 2:6.3.0+dfsg-2ubuntu6.1           |
| libgnutls30t64               | 3.8.3-1.1ubuntu3.5                |
| libgomp1                     | 14.2.0-4ubuntu2~24.04.1           |
| libgpg-error0                | 1.47-3build2.1                    |
| libgprofng0                  | 2.42-4ubuntu2.10                  |
| libgraphite2-3               | 1.3.14-2build1                    |
| libgssapi-krb5-2             | 1.20.1-6ubuntu2.6                 |
| libharfbuzz0b                | 8.3.0-2build2                     |
| libhogweed6t64               | 3.9.1-2.2build1.1                 |
| libhwasan0                   | 14.2.0-4ubuntu2~24.04.1           |
| libice6                      | 2:1.0.10-1build3                  |
| libicu74                     | 74.2-1ubuntu3.1                   |
| libidn2-0                    | 2.3.7-2build1.1                   |
| libisl23                     | 0.26-3build1.1                    |
| libitm1                      | 14.2.0-4ubuntu2~24.04.1           |
| libjansson4                  | 2.14-2build2                      |
| libjbig0                     | 2.1-6.1ubuntu2                    |
| libjpeg-turbo-progs          | 2.1.5-2ubuntu2                    |
| libjpeg-turbo8               | 2.1.5-2ubuntu2                    |
| libjpeg-turbo8-dev           | 2.1.5-2ubuntu2                    |
| libjpeg8                     | 8c-2ubuntu11                      |
| libjs-jquery                 | 3.6.1+dfsg+~3.5.14-1              |
| libjs-sphinxdoc              | 7.2.6-6                           |
| libjs-underscore             | 1.13.4<sub>dfsg+</sub>1.11.4-3    |
| libk5crypto3                 | 1.20.1-6ubuntu2.6                 |
| libkeyutils1                 | 1.6.3-3build1                     |
| libkrb5-3                    | 1.20.1-6ubuntu2.6                 |
| libkrb5support0              | 1.20.1-6ubuntu2.6                 |
| liblapack-dev                | 3.12.0-3build1.1                  |
| liblapack3                   | 3.12.0-3build1.1                  |
| libldap2                     | 2.6.10+dfsg-0ubuntu0.24.04.1      |
| liblerc4                     | 4.0.0+ds-4ubuntu2                 |
| libllvm18                    | 1:18.1.3-1ubuntu1                 |
| libllvm20                    | 1:20.1.2-0ubuntu1~24.04.3         |
| liblsan0                     | 14.2.0-4ubuntu2~24.04.1           |
| liblz4-1                     | 1.9.4-1build1.1                   |
| liblzma-doc                  | 5.6.1+really5.4.5-1ubuntu0.3      |
| liblzma5                     | 5.6.1+really5.4.5-1ubuntu0.3      |
| libmagic-mgc                 | 1:5.45-3build1                    |
| libmagic1t64                 | 1:5.45-3build1                    |
| libmd0                       | 1.1.0-2build1.1                   |
| libmount1                    | 2.39.3-9ubuntu6.5                 |
| libmpc3                      | 1.3.1-1build1.1                   |
| libmpfr6                     | 4.2.1-1build1.1                   |
| libncursesw6                 | 6.4+20240113-1ubuntu2             |
| libnettle8t64                | 3.9.1-2.2build1.1                 |
| libnghttp2-14                | 1.59.0-1ubuntu0.3                 |
| libnpth0t64                  | 1.6-3.1build1                     |
| libobjc-13-dev               | 13.3.0-6ubuntu2~24.04.1           |
| libobjc4                     | 14.2.0-4ubuntu2~24.04.1           |
| libopenblas-dev              | 0.3.26+ds-1ubuntu0.1              |
| libopenblas-pthread-dev      | 0.3.26+ds-1ubuntu0.1              |
| libopenblas0                 | 0.3.26+ds-1ubuntu0.1              |
| libopenblas0-pthread         | 0.3.26+ds-1ubuntu0.1              |
| libp11-kit0                  | 0.25.3-4ubuntu2.1                 |
| libpam-modules               | 1.5.3-5ubuntu5.5                  |
| libpam-modules-bin           | 1.5.3-5ubuntu5.5                  |
| libpam-runtime               | 1.5.3-5ubuntu5.5                  |
| libpam0g                     | 1.5.3-5ubuntu5.5                  |
| libpango-1.0-0               | 1.52.1+ds-1build1                 |
| libpangocairo-1.0-0          | 1.52.1+ds-1build1                 |
| libpangoft2-1.0-0            | 1.52.1+ds-1build1                 |
| libpciaccess0                | 0.17-3ubuntu0.24.04.2             |
| libpcre2-16-0                | 10.42-4ubuntu2.1                  |
| libpcre2-32-0                | 10.42-4ubuntu2.1                  |
| libpcre2-8-0                 | 10.42-4ubuntu2.1                  |
| libpcre2-ocaml               | 7.5.2-1build1                     |
| libpcre2-posix3              | 10.42-4ubuntu2.1                  |
| libperl5.38t64               | 5.38.2-3.2ubuntu0.2               |
| libpixman-1-0                | 0.42.2-1build1                    |
| libpng16-16t64               | 1.6.43-5ubuntu0.6                 |
| libproc2-0                   | 2:4.0.4-4ubuntu3.2                |
| libpsl5t64                   | 0.21.2-1.1build1                  |
| libpython3-stdlib            | 3.12.3-0ubuntu2.1                 |
| libpython3.12-minimal        | 3.12.3-1ubuntu0.13                |
| libpython3.12-stdlib         | 3.12.3-1ubuntu0.13                |
| libquadmath0                 | 14.2.0-4ubuntu2~24.04.1           |
| libreadline8t64              | 8.2-4build1                       |
| librtmp1                     | 2.4+20151223.gitfa8646d.1-2build7 |
| libsasl2-2                   | 2.1.28+dfsg1-5ubuntu3.1           |
| libsasl2-modules-db          | 2.1.28+dfsg1-5ubuntu3.1           |
| libseccomp2                  | 2.5.5-1ubuntu3.1                  |
| libselinux1                  | 3.5-2ubuntu2.1                    |
| libsemanage-common           | 3.5-1build5                       |
| libsemanage2                 | 3.5-1build5                       |
| libsensors-config            | 1:3.6.0-9build1                   |
| libsensors5                  | 1:3.6.0-9build1                   |
| libsepol2                    | 3.5-2build1                       |
| libsframe1                   | 2.42-4ubuntu2.10                  |
| libsharpyuv0                 | 1.3.2-0.4build3                   |
| libsm6                       | 2:1.2.3-1build3                   |
| libsmartcols1                | 2.39.3-9ubuntu6.5                 |
| libsqlite3-0                 | 3.45.1-1ubuntu2.5                 |
| libss2                       | 1.47.0-2.4~exp1ubuntu4.1          |
| libssh-4                     | 0.10.6-2ubuntu0.4                 |
| libssl-dev                   | 3.0.13-0ubuntu3.11                |
| libssl3t64                   | 3.0.13-0ubuntu3.11                |
| libstdc++-13-dev             | 13.3.0-6ubuntu2~24.04.1           |
| libstdc++6                   | 14.2.0-4ubuntu2~24.04.1           |
| libstdlib-ocaml              | 4.14.1-1ubuntu1                   |
| libsystemd0                  | 255.4-1ubuntu8.16                 |
| libtasn1-6                   | 4.19.0-3ubuntu0.24.04.2           |
| libthai-data                 | 0.1.29-2build1                    |
| libthai0                     | 0.1.29-2build1                    |
| libtiff-doc                  | 4.5.1+git230720-4ubuntu2.5        |
| libtiff-opengl               | 4.5.1+git230720-4ubuntu2.5        |
| libtiff-tools                | 4.5.1+git230720-4ubuntu2.5        |
| libtiff6                     | 4.5.1+git230720-4ubuntu2.5        |
| libtiffxx6                   | 4.5.1+git230720-4ubuntu2.5        |
| libtinfo6                    | 6.4+20240113-1ubuntu2             |
| libtsan2                     | 14.2.0-4ubuntu2~24.04.1           |
| libturbojpeg                 | 1:2.1.5-2ubuntu2                  |
| libubsan1                    | 14.2.0-4ubuntu2~24.04.1           |
| libudev1                     | 255.4-1ubuntu8.16                 |
| libunistring5                | 1.1-2build1.1                     |
| libuuid1                     | 2.39.3-9ubuntu6.5                 |
| libvulkan1                   | 1.3.275.0-1build1                 |
| libwebp7                     | 1.3.2-0.4build3                   |
| libx11-6                     | 2:1.8.7-1build1                   |
| libx11-data                  | 2:1.8.7-1build1                   |
| libx11-xcb1                  | 2:1.8.7-1build1                   |
| libxau6                      | 1:1.0.9-1build6                   |
| libxcb-dri3-0                | 1.15-1ubuntu2                     |
| libxcb-glx0                  | 1.15-1ubuntu2                     |
| libxcb-present0              | 1.15-1ubuntu2                     |
| libxcb-randr0                | 1.15-1ubuntu2                     |
| libxcb-render0               | 1.15-1ubuntu2                     |
| libxcb-shm0                  | 1.15-1ubuntu2                     |
| libxcb-sync1                 | 1.15-1ubuntu2                     |
| libxcb-xfixes0               | 1.15-1ubuntu2                     |
| libxcb1                      | 1.15-1ubuntu2                     |
| libxdmcp6                    | 1:1.1.3-0ubuntu6                  |
| libxext6                     | 2:1.3.4-1build2                   |
| libxi6                       | 2:1.8.1-1build1                   |
| libxml2                      | 2.9.14+dfsg-1.3ubuntu3.7          |
| libxrender1                  | 1:0.9.10-1.1build1                |
| libxshmfence1                | 1.3-1build5                       |
| libxt6t64                    | 1:1.2.1-1.2build1                 |
| libxxf86vm1                  | 1:1.1.4-1build4                   |
| libxxhash0                   | 0.8.2-2build1                     |
| libzstd1                     | 1.5.5+dfsg2-2build1.1             |
| linux-libc-dev               | 6.8.0-124.124                     |
| locales                      | 2.39-0ubuntu8.7                   |
| login                        | 1:4.13+dfsg1-4ubuntu3.2           |
| logsave                      | 1.47.0-2.4~exp1ubuntu4.1          |
| lsb-release                  | 12.0-2                            |
| make                         | 4.3-4.1build2                     |
| mawk                         | 1.3.4.20240123-1build1            |
| media-types                  | 10.1.0                            |
| mesa-libgallium              | 25.2.8-0ubuntu0.24.04.2           |
| mount                        | 2.39.3-9ubuntu6.5                 |
| ncurses-base                 | 6.4+20240113-1ubuntu2             |
| ncurses-bin                  | 6.4+20240113-1ubuntu2             |
| netbase                      | 6.4                               |
| ocaml-base                   | 4.14.1-1ubuntu1                   |
| openssl                      | 3.0.13-0ubuntu3.11                |
| pandoc                       | 3.10-1                            |
| passwd                       | 1:4.13+dfsg1-4ubuntu3.2           |
| perl                         | 5.38.2-3.2ubuntu0.2               |
| perl-base                    | 5.38.2-3.2ubuntu0.2               |
| perl-modules-5.38            | 5.38.2-3.2ubuntu0.2               |
| procps                       | 2:4.0.4-4ubuntu3.2                |
| psmisc                       | 23.7-1build1                      |
| pwgen                        | 2.08-2build2                      |
| python-apt-common            | 2.7.7ubuntu5.2                    |
| python3                      | 3.12.3-0ubuntu2.1                 |
| python3-apt                  | 2.7.7ubuntu5.2                    |
| python3-chardet              | 5.2.0+dfsg-1                      |
| python3-debian               | 0.1.49ubuntu2                     |
| python3-minimal              | 3.12.3-0ubuntu2.1                 |
| python3-pkg-resources        | 68.1.2-2ubuntu1.2                 |
| python3.12                   | 3.12.3-1ubuntu0.13                |
| python3.12-minimal           | 3.12.3-1ubuntu0.13                |
| readline-common              | 8.2-4build1                       |
| rpcsvc-proto                 | 1.4.2-0ubuntu7                    |
| rstudio-server               | 2026.05.1+225                     |
| sed                          | 4.9-2ubuntu0.24.04.1              |
| sensible-utils               | 0.0.22                            |
| shared-mime-info             | 2.4-4                             |
| sudo                         | 1.9.15p5-3ubuntu5.24.04.2         |
| sysvinit-utils               | 3.08-6ubuntu3                     |
| tar                          | 1.35+dfsg-3build1                 |
| tzdata                       | 2026a-0ubuntu0.24.04.1            |
| ubuntu-keyring               | 2023.11.28.1                      |
| unminimize                   | 0.2.1                             |
| unzip                        | 6.0-28ubuntu4.1                   |
| util-linux                   | 2.39.3-9ubuntu6.5                 |
| wget                         | 1.21.4-1ubuntu4.1                 |
| x11-common                   | 1:7.7+23ubuntu3                   |
| xfonts-encodings             | 1:1.0.5-0ubuntu2                  |
| xfonts-utils                 | 1:7.7+6build3                     |
| zip                          | 3.0-13ubuntu0.2                   |
| zlib1g                       | 1:1.3.dfsg-3.1ubuntu2.1           |
| zstd                         | 1.5.5+dfsg2-2build1.1             |

### R packages

| package    | version |
|:-----------|:--------|
| docopt     | 0.7.2   |
| littler    | 0.3.23  |
| base       | 4.6.0   |
| boot       | 1.3-32  |
| class      | 7.3-23  |
| cluster    | 2.1.8.2 |
| codetools  | 0.2-20  |
| compiler   | 4.6.0   |
| datasets   | 4.6.0   |
| foreign    | 0.8-91  |
| graphics   | 4.6.0   |
| grDevices  | 4.6.0   |
| grid       | 4.6.0   |
| KernSmooth | 2.23-26 |
| lattice    | 0.22-9  |
| MASS       | 7.3-65  |
| Matrix     | 1.7-5   |
| methods    | 4.6.0   |
| mgcv       | 1.9-4   |
| nlme       | 3.1-169 |
| nnet       | 7.3-20  |
| parallel   | 4.6.0   |
| rpart      | 4.1.27  |
| spatial    | 7.3-18  |
| splines    | 4.6.0   |
| stats      | 4.6.0   |
| stats4     | 4.6.0   |
| survival   | 3.8-6   |
| tcltk      | 4.6.0   |
| tools      | 4.6.0   |
| utils      | 4.6.0   |
