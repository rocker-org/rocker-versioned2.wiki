7eb6c675057a
================
2026-02-01 00:56:45 UTC

- [Image info](#image-info)
  - [Platforms](#platforms)
- [Installed packages](#installed-packages)
  - [apt packages](#apt-packages)
  - [R packages](#r-packages)

*This report was generated from
[`ce70fa0`](https://github.com/rocker-org/rocker-versioned2/tree/ce70fa016a95bd12753b06acbcabb1db0c2c447b),
and based on the amd64 architecture image.*

## Image info

| name | value |
|:---|:---|
| ImageID | `sha256:7eb6c675057a341ad3c762692a94e33d85d7ddfe0e0662abdbddf24f503e81b0` |
| RepoTags | `rocker/rstudio:4`, `rocker/rstudio:4.5`, `rocker/rstudio:4.5.2`, `rocker/rstudio:latest`, `ghcr.io/rocker-org/rstudio:4`, `ghcr.io/rocker-org/rstudio:4.5`, `ghcr.io/rocker-org/rstudio:4.5.2`, `ghcr.io/rocker-org/rstudio:latest` |
| RepoDigests | `rocker/rstudio@sha256:e076d85b18238e5d21f76444231b0db40fff91ec3b11de2c36984bba1394af36`, `ghcr.io/rocker-org/rstudio@sha256:e076d85b18238e5d21f76444231b0db40fff91ec3b11de2c36984bba1394af36` |
| ImageSource | <https://github.com/rocker-org/rocker-versioned2> |
| ImageRevision | 9ec9f3c619dfece766d099b58a85ca4db76126da |
| BaseImage | `docker.io/library/ubuntu:noble` |
| CreatedTime | 2026-01-07T14:03:43.243160845Z |
| Size | 2,439MB |
| Env | PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin, R_VERSION=4.5.2, R_HOME=/usr/local/lib/R, TZ=Etc/UTC, CRAN=<https://p3m.dev/cran/__linux__/noble/latest>, LANG=en_US.UTF-8, S6_VERSION=v2.1.0.2, RSTUDIO_VERSION=2026.01.0+392, DEFAULT_USER=rstudio |
| ExposedPorts | 8787/tcp |
| Entrypoint |  |
| Cmd | \["/init"\] |

You can install this image with a command with a RepoDigests, like the
following:

``` shell
docker pull rocker/rstudio@sha256:e076d85b18238e5d21f76444231b0db40fff91ec3b11de2c36984bba1394af36
```

### Platforms

The digests for each platform are as follows.

| platform | RepoDigests |
|:---|:---|
| linux/amd64 | `docker.io/rocker/rstudio@sha256:600c9078ebcbbb16367d7efbb455579326f144303e22fb6182a8a9476c99d692` |
| linux/arm64 | `docker.io/rocker/rstudio@sha256:330ce39c7f03a16d4ed77d9d59224f8124948f671b115f94de76e02a49f963b0` |
| linux/amd64 | `ghcr.io/rocker-org/rstudio@sha256:600c9078ebcbbb16367d7efbb455579326f144303e22fb6182a8a9476c99d692` |
| linux/arm64 | `ghcr.io/rocker-org/rstudio@sha256:330ce39c7f03a16d4ed77d9d59224f8124948f671b115f94de76e02a49f963b0` |

## Installed packages

### apt packages

| package                      | version                           |
|:-----------------------------|:----------------------------------|
| adduser                      | 3.137ubuntu1                      |
| apt                          | 2.8.3                             |
| base-files                   | 13ubuntu10.3                      |
| base-passwd                  | 3.6.3build1                       |
| bash                         | 5.2.21-2ubuntu4                   |
| bash-completion              | 1:2.11-8                          |
| binutils                     | 2.42-4ubuntu2.8                   |
| binutils-common              | 2.42-4ubuntu2.8                   |
| binutils-x86-64-linux-gnu    | 2.42-4ubuntu2.8                   |
| bsdutils                     | 1:2.39.3-9ubuntu6.4               |
| ca-certificates              | 20240203                          |
| coreutils                    | 9.4-3ubuntu6.1                    |
| cpp                          | 4:13.2.0-7ubuntu1                 |
| cpp-13                       | 13.3.0-6ubuntu2~24.04             |
| cpp-13-x86-64-linux-gnu      | 13.3.0-6ubuntu2~24.04             |
| cpp-x86-64-linux-gnu         | 4:13.2.0-7ubuntu1                 |
| dash                         | 0.5.12-6ubuntu5                   |
| debconf                      | 1.5.86ubuntu1                     |
| debianutils                  | 5.17build1                        |
| diffutils                    | 1:3.10-1build1                    |
| distro-info-data             | 0.60ubuntu0.5                     |
| dpkg                         | 1.22.6ubuntu6.5                   |
| e2fsprogs                    | 1.47.0-2.4~exp1ubuntu4.1          |
| file                         | 1:5.45-3build1                    |
| findutils                    | 4.9.0-5build1                     |
| fontconfig                   | 2.15.0-1.1ubuntu2                 |
| fontconfig-config            | 2.15.0-1.1ubuntu2                 |
| fonts-texgyre                | 20180621-6                        |
| fonts-urw-base35             | 20200910-8                        |
| g++                          | 4:13.2.0-7ubuntu1                 |
| g++-13                       | 13.3.0-6ubuntu2~24.04             |
| g++-13-x86-64-linux-gnu      | 13.3.0-6ubuntu2~24.04             |
| g++-x86-64-linux-gnu         | 4:13.2.0-7ubuntu1                 |
| gcc                          | 4:13.2.0-7ubuntu1                 |
| gcc-13                       | 13.3.0-6ubuntu2~24.04             |
| gcc-13-base                  | 13.3.0-6ubuntu2~24.04             |
| gcc-13-x86-64-linux-gnu      | 13.3.0-6ubuntu2~24.04             |
| gcc-14-base                  | 14.2.0-4ubuntu2~24.04             |
| gcc-x86-64-linux-gnu         | 4:13.2.0-7ubuntu1                 |
| gdebi-core                   | 0.9.5.7+nmu7                      |
| gfortran                     | 4:13.2.0-7ubuntu1                 |
| gfortran-13                  | 13.3.0-6ubuntu2~24.04             |
| gfortran-13-x86-64-linux-gnu | 13.3.0-6ubuntu2~24.04             |
| gfortran-x86-64-linux-gnu    | 4:13.2.0-7ubuntu1                 |
| git                          | 1:2.43.0-1ubuntu7.3               |
| git-man                      | 1:2.43.0-1ubuntu7.3               |
| gpgv                         | 2.4.4-2ubuntu17.3                 |
| grep                         | 3.11-4build1                      |
| gsfonts                      | 2:20200910-8                      |
| gzip                         | 1.12-1ubuntu3.1                   |
| hostname                     | 3.23+nmu2ubuntu2                  |
| init-system-helpers          | 1.66ubuntu1                       |
| libacl1                      | 2.3.2-1build1.1                   |
| libapparmor1                 | 4.0.1really4.0.1-0ubuntu0.24.04.5 |
| libapt-pkg6.0t64             | 2.8.3                             |
| libasan8                     | 14.2.0-4ubuntu2~24.04             |
| libassuan0                   | 2.5.6-1build1                     |
| libatomic1                   | 14.2.0-4ubuntu2~24.04             |
| libattr1                     | 1:2.5.2-1build1.1                 |
| libaudit-common              | 1:3.1.2-2.1build1.1               |
| libaudit1                    | 1:3.1.2-2.1build1.1               |
| libbinutils                  | 2.42-4ubuntu2.8                   |
| libblas-dev                  | 3.12.0-3build1.1                  |
| libblas3                     | 3.12.0-3build1.1                  |
| libblkid1                    | 2.39.3-9ubuntu6.4                 |
| libbrotli1                   | 1.1.0-2build2                     |
| libbsd0                      | 0.12.1-1build1.1                  |
| libbz2-1.0                   | 1.0.8-5.1build0.1                 |
| libbz2-ocaml                 | 0.8.0-1                           |
| libc-bin                     | 2.39-0ubuntu8.6                   |
| libc-dev-bin                 | 2.39-0ubuntu8.6                   |
| libc6                        | 2.39-0ubuntu8.6                   |
| libc6-dev                    | 2.39-0ubuntu8.6                   |
| libcairo2                    | 1.18.0-3build1                    |
| libcap-ng0                   | 0.8.4-2build2                     |
| libcap2                      | 1:2.66-5ubuntu2.2                 |
| libcc1-0                     | 14.2.0-4ubuntu2~24.04             |
| libclang-18-dev              | 1:18.1.3-1ubuntu1                 |
| libclang-common-18-dev       | 1:18.1.3-1ubuntu1                 |
| libclang-dev                 | 1:18.0-59~exp2                    |
| libclang1-18                 | 1:18.1.3-1ubuntu1                 |
| libcom-err2                  | 1.47.0-2.4~exp1ubuntu4.1          |
| libcrypt-dev                 | 1:4.4.36-4build1                  |
| libcrypt1                    | 1:4.4.36-4build1                  |
| libctf-nobfd0                | 2.42-4ubuntu2.8                   |
| libctf0                      | 2.42-4ubuntu2.8                   |
| libcurl3t64-gnutls           | 8.5.0-2ubuntu10.6                 |
| libcurl4t64                  | 8.5.0-2ubuntu10.6                 |
| libdatrie1                   | 0.2.13-3build1                    |
| libdb5.3t64                  | 5.3.28+dfsg2-7                    |
| libdebconfclient0            | 0.271ubuntu3                      |
| libdeflate0                  | 1.19-1build1.1                    |
| libdrm-amdgpu1               | 2.4.122-1~ubuntu0.24.04.2         |
| libdrm-common                | 2.4.122-1~ubuntu0.24.04.2         |
| libdrm-intel1                | 2.4.122-1~ubuntu0.24.04.2         |
| libdrm2                      | 2.4.122-1~ubuntu0.24.04.2         |
| libedit2                     | 3.1-20230828-1build1              |
| libelf1t64                   | 0.190-1.1ubuntu0.1                |
| liberror-perl                | 0.17029-2                         |
| libexpat1                    | 2.6.1-2ubuntu0.3                  |
| libext2fs2t64                | 1.47.0-2.4~exp1ubuntu4.1          |
| libffi8                      | 3.4.6-1build1                     |
| libfontconfig1               | 2.15.0-1.1ubuntu2                 |
| libfontenc1                  | 1:1.1.8-1build1                   |
| libfreetype6                 | 2.13.2+dfsg-1build3               |
| libfribidi0                  | 1.0.13-3build1                    |
| libgbm1                      | 25.0.7-0ubuntu0.24.04.2           |
| libgc1                       | 1:8.2.6-1build1                   |
| libgcc-13-dev                | 13.3.0-6ubuntu2~24.04             |
| libgcc-s1                    | 14.2.0-4ubuntu2~24.04             |
| libgcrypt20                  | 1.10.3-2build1                    |
| libgdbm-compat4t64           | 1.23-5.1build1                    |
| libgdbm6t64                  | 1.23-5.1build1                    |
| libgfortran-13-dev           | 13.3.0-6ubuntu2~24.04             |
| libgfortran5                 | 14.2.0-4ubuntu2~24.04             |
| libgl1                       | 1.7.0-1build1                     |
| libgl1-mesa-dri              | 25.0.7-0ubuntu0.24.04.2           |
| libglib2.0-0t64              | 2.80.0-6ubuntu3.6                 |
| libglib2.0-data              | 2.80.0-6ubuntu3.6                 |
| libglut3.12                  | 3.4.0-1build1                     |
| libglvnd0                    | 1.7.0-1build1                     |
| libglx-mesa0                 | 25.0.7-0ubuntu0.24.04.2           |
| libglx0                      | 1.7.0-1build1                     |
| libgmp10                     | 2:6.3.0+dfsg-2ubuntu6.1           |
| libgnutls30t64               | 3.8.3-1.1ubuntu3.4                |
| libgomp1                     | 14.2.0-4ubuntu2~24.04             |
| libgpg-error0                | 1.47-3build2.1                    |
| libgprofng0                  | 2.42-4ubuntu2.8                   |
| libgraphite2-3               | 1.3.14-2build1                    |
| libgssapi-krb5-2             | 1.20.1-6ubuntu2.6                 |
| libharfbuzz0b                | 8.3.0-2build2                     |
| libhogweed6t64               | 3.9.1-2.2build1.1                 |
| libhwasan0                   | 14.2.0-4ubuntu2~24.04             |
| libice6                      | 2:1.0.10-1build3                  |
| libicu74                     | 74.2-1ubuntu3.1                   |
| libidn2-0                    | 2.3.7-2build1.1                   |
| libisl23                     | 0.26-3build1.1                    |
| libitm1                      | 14.2.0-4ubuntu2~24.04             |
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
| libldap2                     | 2.6.7+dfsg-1~exp1ubuntu8.2        |
| liblerc4                     | 4.0.0+ds-4ubuntu2                 |
| libllvm18                    | 1:18.1.3-1ubuntu1                 |
| libllvm20                    | 1:20.1.2-0ubuntu1~24.04.2         |
| liblsan0                     | 14.2.0-4ubuntu2~24.04             |
| liblz4-1                     | 1.9.4-1build1.1                   |
| liblzma-doc                  | 5.6.1+really5.4.5-1ubuntu0.2      |
| liblzma5                     | 5.6.1+really5.4.5-1ubuntu0.2      |
| libmagic-mgc                 | 1:5.45-3build1                    |
| libmagic1t64                 | 1:5.45-3build1                    |
| libmd0                       | 1.1.0-2build1.1                   |
| libmount1                    | 2.39.3-9ubuntu6.4                 |
| libmpc3                      | 1.3.1-1build1.1                   |
| libmpfr6                     | 4.2.1-1build1.1                   |
| libncursesw6                 | 6.4+20240113-1ubuntu2             |
| libnettle8t64                | 3.9.1-2.2build1.1                 |
| libnghttp2-14                | 1.59.0-1ubuntu0.2                 |
| libnpth0t64                  | 1.6-3.1build1                     |
| libobjc-13-dev               | 13.3.0-6ubuntu2~24.04             |
| libobjc4                     | 14.2.0-4ubuntu2~24.04             |
| libopenblas-dev              | 0.3.26+ds-1                       |
| libopenblas-pthread-dev      | 0.3.26+ds-1                       |
| libopenblas0                 | 0.3.26+ds-1                       |
| libopenblas0-pthread         | 0.3.26+ds-1                       |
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
| libpng16-16t64               | 1.6.43-5ubuntu0.1                 |
| libproc2-0                   | 2:4.0.4-4ubuntu3.2                |
| libpsl5t64                   | 0.21.2-1.1build1                  |
| libpython3-stdlib            | 3.12.3-0ubuntu2.1                 |
| libpython3.12-minimal        | 3.12.3-1ubuntu0.9                 |
| libpython3.12-stdlib         | 3.12.3-1ubuntu0.9                 |
| libquadmath0                 | 14.2.0-4ubuntu2~24.04             |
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
| libsframe1                   | 2.42-4ubuntu2.8                   |
| libsharpyuv0                 | 1.3.2-0.4build3                   |
| libsm6                       | 2:1.2.3-1build3                   |
| libsmartcols1                | 2.39.3-9ubuntu6.4                 |
| libsqlite3-0                 | 3.45.1-1ubuntu2.5                 |
| libss2                       | 1.47.0-2.4~exp1ubuntu4.1          |
| libssh-4                     | 0.10.6-2ubuntu0.2                 |
| libssl-dev                   | 3.0.13-0ubuntu3.6                 |
| libssl3t64                   | 3.0.13-0ubuntu3.6                 |
| libstdc++-13-dev             | 13.3.0-6ubuntu2~24.04             |
| libstdc++6                   | 14.2.0-4ubuntu2~24.04             |
| libstdlib-ocaml              | 4.14.1-1ubuntu1                   |
| libsystemd0                  | 255.4-1ubuntu8.12                 |
| libtasn1-6                   | 4.19.0-3ubuntu0.24.04.1           |
| libthai-data                 | 0.1.29-2build1                    |
| libthai0                     | 0.1.29-2build1                    |
| libtiff-doc                  | 4.5.1+git230720-4ubuntu2.4        |
| libtiff-opengl               | 4.5.1+git230720-4ubuntu2.4        |
| libtiff-tools                | 4.5.1+git230720-4ubuntu2.4        |
| libtiff6                     | 4.5.1+git230720-4ubuntu2.4        |
| libtiffxx6                   | 4.5.1+git230720-4ubuntu2.4        |
| libtinfo6                    | 6.4+20240113-1ubuntu2             |
| libtsan2                     | 14.2.0-4ubuntu2~24.04             |
| libturbojpeg                 | 1:2.1.5-2ubuntu2                  |
| libubsan1                    | 14.2.0-4ubuntu2~24.04             |
| libudev1                     | 255.4-1ubuntu8.12                 |
| libunistring5                | 1.1-2build1.1                     |
| libuuid1                     | 2.39.3-9ubuntu6.4                 |
| libvulkan1                   | 1.3.275.0-1build1                 |
| libwayland-server0           | 1.22.0-2.1build1                  |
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
| libxml2                      | 2.9.14+dfsg-1.3ubuntu3.6          |
| libxrender1                  | 1:0.9.10-1.1build1                |
| libxshmfence1                | 1.3-1build5                       |
| libxt6t64                    | 1:1.2.1-1.2build1                 |
| libxxf86vm1                  | 1:1.1.4-1build4                   |
| libxxhash0                   | 0.8.2-2build1                     |
| libzstd1                     | 1.5.5+dfsg2-2build1.1             |
| linux-libc-dev               | 6.8.0-90.91                       |
| locales                      | 2.39-0ubuntu8.6                   |
| login                        | 1:4.13+dfsg1-4ubuntu3.2           |
| logsave                      | 1.47.0-2.4~exp1ubuntu4.1          |
| lsb-release                  | 12.0-2                            |
| make                         | 4.3-4.1build2                     |
| mawk                         | 1.3.4.20240123-1build1            |
| media-types                  | 10.1.0                            |
| mesa-libgallium              | 25.0.7-0ubuntu0.24.04.2           |
| mount                        | 2.39.3-9ubuntu6.4                 |
| ncurses-base                 | 6.4+20240113-1ubuntu2             |
| ncurses-bin                  | 6.4+20240113-1ubuntu2             |
| netbase                      | 6.4                               |
| ocaml-base                   | 4.14.1-1ubuntu1                   |
| openssl                      | 3.0.13-0ubuntu3.6                 |
| pandoc                       | 3.8.3-1                           |
| passwd                       | 1:4.13+dfsg1-4ubuntu3.2           |
| perl                         | 5.38.2-3.2ubuntu0.2               |
| perl-base                    | 5.38.2-3.2ubuntu0.2               |
| perl-modules-5.38            | 5.38.2-3.2ubuntu0.2               |
| procps                       | 2:4.0.4-4ubuntu3.2                |
| psmisc                       | 23.7-1build1                      |
| pwgen                        | 2.08-2build2                      |
| python-apt-common            | 2.7.7ubuntu5.1                    |
| python3                      | 3.12.3-0ubuntu2.1                 |
| python3-apt                  | 2.7.7ubuntu5.1                    |
| python3-chardet              | 5.2.0+dfsg-1                      |
| python3-debian               | 0.1.49ubuntu2                     |
| python3-minimal              | 3.12.3-0ubuntu2.1                 |
| python3-pkg-resources        | 68.1.2-2ubuntu1.2                 |
| python3.12                   | 3.12.3-1ubuntu0.9                 |
| python3.12-minimal           | 3.12.3-1ubuntu0.9                 |
| readline-common              | 8.2-4build1                       |
| rpcsvc-proto                 | 1.4.2-0ubuntu7                    |
| rstudio-server               | 2026.01.0+392                     |
| sed                          | 4.9-2build1                       |
| sensible-utils               | 0.0.22                            |
| shared-mime-info             | 2.4-4                             |
| sudo                         | 1.9.15p5-3ubuntu5.24.04.1         |
| sysvinit-utils               | 3.08-6ubuntu3                     |
| tar                          | 1.35+dfsg-3build1                 |
| tzdata                       | 2025b-0ubuntu0.24.04.1            |
| ubuntu-keyring               | 2023.11.28.1                      |
| unminimize                   | 0.2.1                             |
| unzip                        | 6.0-28ubuntu4.1                   |
| util-linux                   | 2.39.3-9ubuntu6.4                 |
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
| littler    | 0.3.21  |
| base       | 4.5.2   |
| boot       | 1.3-32  |
| class      | 7.3-23  |
| cluster    | 2.1.8.1 |
| codetools  | 0.2-20  |
| compiler   | 4.5.2   |
| datasets   | 4.5.2   |
| foreign    | 0.8-90  |
| graphics   | 4.5.2   |
| grDevices  | 4.5.2   |
| grid       | 4.5.2   |
| KernSmooth | 2.23-26 |
| lattice    | 0.22-7  |
| MASS       | 7.3-65  |
| Matrix     | 1.7-4   |
| methods    | 4.5.2   |
| mgcv       | 1.9-3   |
| nlme       | 3.1-168 |
| nnet       | 7.3-20  |
| parallel   | 4.5.2   |
| rpart      | 4.1.24  |
| spatial    | 7.3-18  |
| splines    | 4.5.2   |
| stats      | 4.5.2   |
| stats4     | 4.5.2   |
| survival   | 3.8-3   |
| tcltk      | 4.5.2   |
| tools      | 4.5.2   |
| utils      | 4.5.2   |
