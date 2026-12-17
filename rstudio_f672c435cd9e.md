f672c435cd9e
================
2026-12-17 12:42:09 UTC

- [Image info](#image-info)
  - [Platforms](#platforms)
- [Installed packages](#installed-packages)
  - [apt packages](#apt-packages)
  - [R packages](#r-packages)

*This report was generated from
[`407cc06`](https://github.com/rocker-org/rocker-versioned2/tree/407cc064a80658950bedf96a0acdfa4e61edaf23),
and based on the amd64 architecture image.*

## Image info

| name | value |
|:---|:---|
| ImageID | `sha256:f672c435cd9e5f6b5745f2ebcfc75cdc91c60cd01e673bb31d4abe9fccfc9c2e` |
| RepoTags | `rocker/rstudio:4`, `rocker/rstudio:4.6`, `rocker/rstudio:4.6.2`, `rocker/rstudio:latest`, `ghcr.io/rocker-org/rstudio:4`, `ghcr.io/rocker-org/rstudio:4.6`, `ghcr.io/rocker-org/rstudio:4.6.2`, `ghcr.io/rocker-org/rstudio:latest` |
| RepoDigests | `rocker/rstudio@sha256:f672c435cd9e5f6b5745f2ebcfc75cdc91c60cd01e673bb31d4abe9fccfc9c2e`, `ghcr.io/rocker-org/rstudio@sha256:f672c435cd9e5f6b5745f2ebcfc75cdc91c60cd01e673bb31d4abe9fccfc9c2e` |
| ImageSource | <https://github.com/rocker-org/rocker-versioned2> |
| ImageRevision | 407cc064a80658950bedf96a0acdfa4e61edaf23 |
| BaseImage | `docker.io/library/ubuntu:resolute` |
| CreatedTime | 2026-12-17T12:11:12.081054126Z |
| Size | 946MB |
| Env | PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin, R_VERSION=4.6.2, R_HOME=/usr/local/lib/R, TZ=Etc/UTC, CRAN=<https://p3m.dev/cran/__linux__/resolute/latest>, LANG=en_US.UTF-8, S6_VERSION=v2.1.0.2, RSTUDIO_VERSION=2026.12.0+298, DEFAULT_USER=rstudio |
| ExposedPorts | 8787/tcp |
| Entrypoint |  |
| Cmd | \["/init"\] |

You can install this image with a command with a RepoDigests, like the
following:

```shell
docker pull rocker/rstudio@sha256:f672c435cd9e5f6b5745f2ebcfc75cdc91c60cd01e673bb31d4abe9fccfc9c2e
```

### Platforms

The digests for each platform are as follows.

| platform | RepoDigests |
|:---|:---|
| linux/amd64 | `docker.io/rocker/rstudio@sha256:6e7e6e81c390fa4d4df4b5e1983b612537dcbbce326751dc214512a29f206e46` |
| linux/arm64 | `docker.io/rocker/rstudio@sha256:1b96db97d1a6fc1eee680a860326ebfe6804a2f01851ebc76db00eaa53ad31ae` |
| linux/amd64 | `ghcr.io/rocker-org/rstudio@sha256:6e7e6e81c390fa4d4df4b5e1983b612537dcbbce326751dc214512a29f206e46` |
| linux/arm64 | `ghcr.io/rocker-org/rstudio@sha256:1b96db97d1a6fc1eee680a860326ebfe6804a2f01851ebc76db00eaa53ad31ae` |

## Installed packages

### apt packages

| package                      | version                            |
|:-----------------------------|:-----------------------------------|
| apt                          | 3.2.1ubuntu0.1                     |
| base-files                   | 14ubuntu6.3                        |
| base-passwd                  | 3.6.8                              |
| bash                         | 5.3-2ubuntu1                       |
| bash-completion              | 1:2.16.0-8build1                   |
| binutils                     | 2.46-3ubuntu2.2                    |
| binutils-common              | 2.46-3ubuntu2.2                    |
| binutils-x86-64-linux-gnu    | 2.46-3ubuntu2.2                    |
| bsdutils                     | 1:2.41.3-3ubuntu2.4                |
| ca-certificates              | 20261130ubuntu0.26.04.1            |
| coreutils                    | 9.5-1ubuntu2+0.0.0\~ubuntu25       |
| coreutils-from-uutils        | 0.0.0\~ubuntu25                    |
| cpp                          | 4:15.2.0-5ubuntu1                  |
| cpp-15                       | 15.2.0-16ubuntu1                   |
| cpp-15-x86-64-linux-gnu      | 15.2.0-16ubuntu1                   |
| cpp-x86-64-linux-gnu         | 4:15.2.0-5ubuntu1                  |
| dash                         | 0.5.12-12ubuntu3                   |
| dbus                         | 1.16.2-2ubuntu4.1                  |
| dbus-bin                     | 1.16.2-2ubuntu4.1                  |
| dbus-daemon                  | 1.16.2-2ubuntu4.1                  |
| dbus-session-bus-common      | 1.16.2-2ubuntu4.1                  |
| dbus-system-bus-common       | 1.16.2-2ubuntu4.1                  |
| dbus-user-session            | 1.16.2-2ubuntu4.1                  |
| debconf                      | 1.5.92                             |
| debianutils                  | 5.23.2build1                       |
| diffutils                    | 1:3.12-1ubuntu0.1                  |
| distro-info-data             | 2026.10.12-0ubuntu0.26.04.1        |
| dpkg                         | 1.23.7ubuntu1.1                    |
| e2fsprogs                    | 1.47.2-3ubuntu4                    |
| file                         | 1:5.46-5build2                     |
| findutils                    | 4.10.0-3build2                     |
| fontconfig                   | 2.17.1-3ubuntu1                    |
| fontconfig-config            | 2.17.1-3ubuntu1                    |
| fonts-texgyre                | 20180621-7                         |
| fonts-urw-base35             | 20200910-8build1                   |
| g++                          | 4:15.2.0-5ubuntu1                  |
| g++-15                       | 15.2.0-16ubuntu1                   |
| g++-15-x86-64-linux-gnu      | 15.2.0-16ubuntu1                   |
| g++-x86-64-linux-gnu         | 4:15.2.0-5ubuntu1                  |
| gcc                          | 4:15.2.0-5ubuntu1                  |
| gcc-15                       | 15.2.0-16ubuntu1                   |
| gcc-15-base                  | 15.2.0-16ubuntu1                   |
| gcc-15-x86-64-linux-gnu      | 15.2.0-16ubuntu1                   |
| gcc-16-base                  | 16-20260322-1ubuntu1.1             |
| gcc-x86-64-linux-gnu         | 4:15.2.0-5ubuntu1                  |
| gdebi-core                   | 0.9.5.8                            |
| gfortran                     | 4:15.2.0-5ubuntu1                  |
| gfortran-15                  | 15.2.0-16ubuntu1                   |
| gfortran-15-x86-64-linux-gnu | 15.2.0-16ubuntu1                   |
| gfortran-x86-64-linux-gnu    | 4:15.2.0-5ubuntu1                  |
| git                          | 1:2.53.0-1ubuntu1.2                |
| git-man                      | 1:2.53.0-1ubuntu1.2                |
| gnu-coreutils                | 9.7-3ubuntu2.1                     |
| gpgv                         | 2.4.8-4ubuntu3.1                   |
| grep                         | 3.12-1                             |
| gsfonts                      | 2:20200910-8build1                 |
| gzip                         | 1.14-1\~exp2ubuntu1.1              |
| hostname                     | 3.25build1                         |
| init-system-helpers          | 1.69                               |
| libacl1                      | 2.3.2-2                            |
| libapparmor1                 | 5.0.2-0ubuntu1\~26.04.1            |
| libapt-pkg7.0                | 3.2.1ubuntu0.1                     |
| libasan8                     | 16-20260322-1ubuntu1.1             |
| libatomic1                   | 16-20260322-1ubuntu1.1             |
| libattr1                     | 1:2.5.2-4ubuntu0.1                 |
| libaudit-common              | 1:4.1.2-1ubuntu0.1                 |
| libaudit1                    | 1:4.1.2-1ubuntu0.1                 |
| libbinutils                  | 2.46-3ubuntu2.2                    |
| libblas-dev                  | 3.12.1-7ubuntu1                    |
| libblas3                     | 3.12.1-7ubuntu1                    |
| libblkid1                    | 2.41.3-3ubuntu2.4                  |
| libbrotli1                   | 1.2.0-3ubuntu0.1                   |
| libbsd0                      | 0.12.2-2build2                     |
| libbz2-1.0                   | 1.0.8-6ubuntu0.1                   |
| libbz2-ocaml                 | 0.8.0-3build1                      |
| libc-bin                     | 2.43-2ubuntu2.8                    |
| libc-dev-bin                 | 2.43-2ubuntu2.8                    |
| libc-gconv-modules-extra     | 2.43-2ubuntu2.8                    |
| libc6                        | 2.43-2ubuntu2.8                    |
| libc6-dev                    | 2.43-2ubuntu2.8                    |
| libcairo2                    | 1.18.4-3                           |
| libcap-ng0                   | 0.8.5-4build5                      |
| libcc1-0                     | 16-20260322-1ubuntu1.1             |
| libclang-21-dev              | 1:21.1.8-6ubuntu1                  |
| libclang-common-21-dev       | 1:21.1.8-6ubuntu1                  |
| libclang-dev                 | 1:21.1.6-71                        |
| libclang1-21                 | 1:21.1.8-6ubuntu1                  |
| libcom-err2                  | 1.47.2-3ubuntu4                    |
| libcrypt1                    | 1:4.5.1-1                          |
| libctf-nobfd0                | 2.46-3ubuntu2.2                    |
| libctf0                      | 2.46-3ubuntu2.2                    |
| libcurl3t64-gnutls           | 8.18.0-1ubuntu2.8                  |
| libcurl4t64                  | 8.18.0-1ubuntu2.8                  |
| libdatrie1                   | 0.2.14-1                           |
| libdb5.3t64                  | 5.3.28+dfsg2-10ubuntu1             |
| libdbus-1-3                  | 1.16.2-2ubuntu4.1                  |
| libdebconfclient0            | 0.280ubuntu1                       |
| libdeflate0                  | 1.23-2ubuntu1                      |
| libdrm-amdgpu1               | 2.4.134-3\~ubuntu0.26.04.1         |
| libdrm-common                | 2.4.134-3\~ubuntu0.26.04.1         |
| libdrm-intel1                | 2.4.134-3\~ubuntu0.26.04.1         |
| libdrm2                      | 2.4.134-3\~ubuntu0.26.04.1         |
| libedit2                     | 3.1-20251016-1                     |
| libelf1t64                   | 0.194-4                            |
| liberror-perl                | 0.17030-1                          |
| libexpat1                    | 2.7.4-1ubuntu0.5                   |
| libext2fs2t64                | 1.47.2-3ubuntu4                    |
| libffi8                      | 3.5.2-4                            |
| libfontconfig1               | 2.17.1-3ubuntu1                    |
| libfontenc1                  | 1:1.1.8-1build2                    |
| libfreetype6                 | 2.14.2+dfsg-1ubuntu0.2             |
| libfribidi0                  | 1.0.16-5                           |
| libgbm1                      | 26.2.4-1ubuntu1\~26.04.1           |
| libgc1                       | 1:8.2.12-1                         |
| libgcc-15-dev                | 15.2.0-16ubuntu1                   |
| libgcc-s1                    | 16-20260322-1ubuntu1.1             |
| libgcrypt20                  | 1.12.0-2ubuntu1.1                  |
| libgdbm-compat4t64           | 1.26-1build1                       |
| libgdbm6t64                  | 1.26-1build1                       |
| libgfortran-15-dev           | 15.2.0-16ubuntu1                   |
| libgfortran5                 | 16-20260322-1ubuntu1.1             |
| libgl1                       | 1.7.0-3                            |
| libgl1-mesa-dri              | 26.2.4-1ubuntu1\~26.04.1           |
| libglib2.0-0t64              | 2.88.0-1ubuntu0.1                  |
| libglib2.0-data              | 2.88.0-1ubuntu0.1                  |
| libglut3.12                  | 3.4.0-6                            |
| libglvnd0                    | 1.7.0-3                            |
| libglx-mesa0                 | 26.2.4-1ubuntu1\~26.04.1           |
| libglx0                      | 1.7.0-3                            |
| libgmp10                     | 2:6.3.0+dfsg-5ubuntu2              |
| libgnutls30t64               | 3.8.12-2ubuntu1.1                  |
| libgomp1                     | 16-20260322-1ubuntu1.1             |
| libgpg-error0                | 1.58-2                             |
| libgprofng0                  | 2.46-3ubuntu2.2                    |
| libgraphite2-3               | 1.3.14-11ubuntu1.1                 |
| libgssapi-krb5-2             | 1.22.1-2ubuntu4.3                  |
| libharfbuzz0b                | 12.3.2-2                           |
| libhogweed6t64               | 3.10.2-1                           |
| libhwasan0                   | 16-20260322-1ubuntu1.1             |
| libice6                      | 2:1.1.1-1build1                    |
| libicu78                     | 78.2-2ubuntu1.1                    |
| libidn2-0                    | 2.3.8-4build1                      |
| libisl23                     | 0.27-1build1                       |
| libitm1                      | 16-20260322-1ubuntu1.1             |
| libjansson4                  | 2.14-2build4                       |
| libjbig0                     | 2.1-6.1ubuntu3                     |
| libjpeg-turbo-progs          | 2.1.5-4ubuntu4                     |
| libjpeg-turbo8               | 2.1.5-4ubuntu4                     |
| libjpeg-turbo8-dev           | 2.1.5-4ubuntu4                     |
| libjpeg8                     | 8c-2ubuntu12                       |
| libjs-jquery                 | 3.7.1+dfsg+\~3.5.33-1build1        |
| libjs-sphinxdoc              | 8.2.3-12                           |
| libjs-underscore             | 1.13.8<sub>dfsg+</sub>1.13.0-1     |
| libk5crypto3                 | 1.22.1-2ubuntu4.3                  |
| libkeyutils1                 | 1.6.3-6ubuntu3                     |
| libkrb5-3                    | 1.22.1-2ubuntu4.3                  |
| libkrb5support0              | 1.22.1-2ubuntu4.3                  |
| liblapack-dev                | 3.12.1-7ubuntu1                    |
| liblapack3                   | 3.12.1-7ubuntu1                    |
| libldap-common               | 2.6.13+dfsg-0ubuntu0.26.04.1       |
| libldap2                     | 2.6.13+dfsg-0ubuntu0.26.04.1       |
| liblerc4                     | 4.0.0+ds-5ubuntu2                  |
| libllvm21                    | 1:21.1.8-6ubuntu1                  |
| libllvm22                    | 1:22.1.2-1ubuntu1                  |
| liblsan0                     | 16-20260322-1ubuntu1.1             |
| liblz4-1                     | 1.10.0-8                           |
| liblzma-doc                  | 5.8.3-1ubuntu0.1                   |
| liblzma5                     | 5.8.3-1ubuntu0.1                   |
| libmagic-mgc                 | 1:5.46-5build2                     |
| libmagic1t64                 | 1:5.46-5build2                     |
| libmd0                       | 1.1.0-2build4                      |
| libmount1                    | 2.41.3-3ubuntu2.4                  |
| libmpc3                      | 1.3.1-3                            |
| libmpfr6                     | 4.2.2-3                            |
| libncursesw6                 | 6.6+20251231-1                     |
| libnettle8t64                | 3.10.2-1                           |
| libnghttp2-14                | 1.68.0-2ubuntu0.3                  |
| libobjc-15-dev               | 15.2.0-16ubuntu1                   |
| libobjc4                     | 16-20260322-1ubuntu1.1             |
| libopenblas-dev              | 0.3.32+ds-5                        |
| libopenblas-pthread-dev      | 0.3.32+ds-5                        |
| libopenblas0                 | 0.3.32+ds-5                        |
| libopenblas0-pthread         | 0.3.32+ds-5                        |
| libp11-kit0                  | 0.26.2-2                           |
| libpam-modules               | 1.7.0-5ubuntu3.2                   |
| libpam-modules-bin           | 1.7.0-5ubuntu3.2                   |
| libpam-runtime               | 1.7.0-5ubuntu3.2                   |
| libpam-systemd               | 259.9-0ubuntu0.1                   |
| libpam0g                     | 1.7.0-5ubuntu3.2                   |
| libpango-1.0-0               | 1.57.0-1ubuntu0.1                  |
| libpangocairo-1.0-0          | 1.57.0-1ubuntu0.1                  |
| libpangoft2-1.0-0            | 1.57.0-1ubuntu0.1                  |
| libpciaccess0                | 0.18.1-1ubuntu4.1                  |
| libpcre2-16-0                | 10.46-1ubuntu0.1                   |
| libpcre2-32-0                | 10.46-1ubuntu0.1                   |
| libpcre2-8-0                 | 10.46-1ubuntu0.1                   |
| libpcre2-ocaml               | 8.0.4-1build2                      |
| libpcre2-posix3              | 10.46-1ubuntu0.1                   |
| libperl5.40                  | 5.40.1-7ubuntu0.6                  |
| libpixman-1-0                | 0.46.4-1                           |
| libpng16-16t64               | 1.6.57-1ubuntu0.1                  |
| libproc2-0                   | 2:4.0.4-9ubuntu1                   |
| libpsl5t64                   | 0.21.2-1.1build2                   |
| libpython3-stdlib            | 3.14.3-0ubuntu2                    |
| libpython3.14-minimal        | 3.14.4-1ubuntu0.2                  |
| libpython3.14-stdlib         | 3.14.4-1ubuntu0.2                  |
| libquadmath0                 | 16-20260322-1ubuntu1.1             |
| libreadline8t64              | 8.3-4                              |
| librtmp1                     | 2.4+20151223.gitfa8646d.1-3        |
| libsasl2-2                   | 2.1.28+dfsg1-9ubuntu3.1            |
| libsasl2-modules-db          | 2.1.28+dfsg1-9ubuntu3.1            |
| libseccomp2                  | 2.6.0-2ubuntu5                     |
| libselinux1                  | 3.9-4build1                        |
| libsemanage-common           | 3.9-1build1                        |
| libsemanage2                 | 3.9-1build1                        |
| libsensors-config            | 1:3.6.2-2build1                    |
| libsensors5                  | 1:3.6.2-2build1                    |
| libsepol2                    | 3.9-2                              |
| libsframe3                   | 2.46-3ubuntu2.2                    |
| libsharpyuv0                 | 1.5.0-0.1build1                    |
| libsm6                       | 2:1.2.6-1build1                    |
| libsmartcols1                | 2.41.3-3ubuntu2.4                  |
| libsqlite3-0                 | 3.46.1-9ubuntu0.5                  |
| libss2                       | 1.47.2-3ubuntu4                    |
| libssh2-1t64                 | 1.11.1-1ubuntu0.26.04.4            |
| libssl-dev                   | 3.5.5-1ubuntu3.8                   |
| libssl3t64                   | 3.5.5-1ubuntu3.8                   |
| libstdc++-15-dev             | 15.2.0-16ubuntu1                   |
| libstdc++6                   | 16-20260322-1ubuntu1.1             |
| libstdlib-ocaml              | 5.4.0-3ubuntu1                     |
| libsystemd-shared            | 259.9-0ubuntu0.1                   |
| libsystemd0                  | 259.9-0ubuntu0.1                   |
| libtasn1-6                   | 4.21.0-2                           |
| libthai-data                 | 0.1.30-1                           |
| libthai0                     | 0.1.30-1                           |
| libtiff-doc                  | 4.7.0-3ubuntu5.2                   |
| libtiff-opengl               | 4.7.0-3ubuntu5.2                   |
| libtiff-tools                | 4.7.0-3ubuntu5.2                   |
| libtiff6                     | 4.7.0-3ubuntu5.2                   |
| libtiffxx6                   | 4.7.0-3ubuntu5.2                   |
| libtinfo6                    | 6.6+20251231-1                     |
| libtsan2                     | 16-20260322-1ubuntu1.1             |
| libturbojpeg0                | 1:2.1.5-4ubuntu4                   |
| libubsan1                    | 16-20260322-1ubuntu1.1             |
| libudev1                     | 259.9-0ubuntu0.1                   |
| libunistring5                | 1.3-2build1                        |
| libuuid1                     | 2.41.3-3ubuntu2.4                  |
| libvulkan1                   | 1.4.341.0-1                        |
| libwebp7                     | 1.5.0-0.1build1                    |
| libx11-6                     | 2:1.8.13-1ubuntu0.1                |
| libx11-data                  | 2:1.8.13-1ubuntu0.1                |
| libx11-xcb1                  | 2:1.8.13-1ubuntu0.1                |
| libxau6                      | 1:1.0.11-1build2                   |
| libxcb-dri3-0                | 1.17.0-2ubuntu1                    |
| libxcb-glx0                  | 1.17.0-2ubuntu1                    |
| libxcb-present0              | 1.17.0-2ubuntu1                    |
| libxcb-randr0                | 1.17.0-2ubuntu1                    |
| libxcb-render0               | 1.17.0-2ubuntu1                    |
| libxcb-shm0                  | 1.17.0-2ubuntu1                    |
| libxcb-sync1                 | 1.17.0-2ubuntu1                    |
| libxcb-xfixes0               | 1.17.0-2ubuntu1                    |
| libxcb1                      | 1.17.0-2ubuntu1                    |
| libxdmcp6                    | 1:1.1.5-2                          |
| libxext6                     | 2:1.3.4-1build3                    |
| libxi6                       | 2:1.8.2-2ubuntu0.26.04.2           |
| libxml2-16                   | 2.15.2+dfsg-0.1ubuntu0.3           |
| libxrender1                  | 1:0.9.12-1ubuntu0.26.04.1          |
| libxshmfence1                | 1.3.3-1build1                      |
| libxt6t64                    | 1:1.2.1-1.3build1                  |
| libxxf86vm1                  | 1:1.1.4-2                          |
| libxxhash0                   | 0.8.3-2build1                      |
| libz3-4                      | 4.13.3-1build1                     |
| libzstd1                     | 1.5.7+dfsg-3ubuntu0.1              |
| linux-libc-dev               | 7.0.0-48.48                        |
| locales                      | 2.43-2ubuntu2.8                    |
| login                        | 1:4.16.0-2+really2.41.3-3ubuntu2.4 |
| login.defs                   | 1:4.17.4-2ubuntu3                  |
| logsave                      | 1.47.2-3ubuntu4                    |
| lsb-release                  | 12.1-2build1                       |
| make                         | 4.4.1-3                            |
| mawk                         | 1.3.4.20260129-1                   |
| media-types                  | 14.0.0build1                       |
| mesa-libgallium              | 26.2.4-1ubuntu1\~26.04.1           |
| mount                        | 2.41.3-3ubuntu2.4                  |
| ncurses-base                 | 6.6+20251231-1                     |
| ncurses-bin                  | 6.6+20251231-1                     |
| netbase                      | 6.5build1                          |
| ocaml-base                   | 5.4.0-3ubuntu1                     |
| openssl                      | 3.5.5-1ubuntu3.8                   |
| openssl-provider-legacy      | 3.5.5-1ubuntu3.8                   |
| pandoc                       | 3.15-1                             |
| passwd                       | 1:4.17.4-2ubuntu3                  |
| perl                         | 5.40.1-7ubuntu0.6                  |
| perl-base                    | 5.40.1-7ubuntu0.6                  |
| perl-modules-5.40            | 5.40.1-7ubuntu0.6                  |
| procps                       | 2:4.0.4-9ubuntu1                   |
| psmisc                       | 23.7-2ubuntu2                      |
| pwgen                        | 2.08-2build3                       |
| python-apt-common            | 3.1.0ubuntu1.1                     |
| python3                      | 3.14.3-0ubuntu2                    |
| python3-apt                  | 3.1.0ubuntu1.1                     |
| python3-debian               | 1.0.1ubuntu2                       |
| python3-minimal              | 3.14.3-0ubuntu2                    |
| python3.14                   | 3.14.4-1ubuntu0.2                  |
| python3.14-minimal           | 3.14.4-1ubuntu0.2                  |
| readline-common              | 8.3-4                              |
| rpcsvc-proto                 | 1.4.3-1build1                      |
| rstudio-server               | 2026.12.0+298                      |
| rust-coreutils               | 0.10.0-1ubuntu2\~26.04.1           |
| sed                          | 4.9-2ubuntu1                       |
| sensible-utils               | 0.0.26build1                       |
| shared-mime-info             | 2.4-5build3                        |
| sudo                         | 1.9.17p2-1ubuntu3.3                |
| sudo-common                  | 1.2ubuntu                          |
| systemd                      | 259.9-0ubuntu0.1                   |
| systemd-sysv                 | 259.9-0ubuntu0.1                   |
| sysvinit-utils               | 3.15-5ubuntu1                      |
| tar                          | 1.35+dfsg-4ubuntu0.4               |
| tzdata                       | 2026f-0ubuntu0.26.04.1             |
| ubuntu-keyring               | 2023.11.28.1build1                 |
| unzip                        | 6.0-29ubuntu1                      |
| util-linux                   | 2.41.3-3ubuntu2.4                  |
| wget                         | 1.25.0-2ubuntu4.5                  |
| x11-common                   | 1:7.7+26ubuntu1                    |
| xfonts-encodings             | 1:1.0.5-0ubuntu3                   |
| xfonts-utils                 | 1:7.7+7build1                      |
| zip                          | 3.0-15ubuntu3.1                    |
| zlib1g                       | 1:1.3.dfsg+really1.3.1-1ubuntu3.2  |

### R packages

| package    | version |
|:-----------|:--------|
| docopt     | 0.7.2   |
| littler    | 0.3.24  |
| base       | 4.6.2   |
| boot       | 1.3-32  |
| class      | 7.3-24  |
| cluster    | 2.1.8.3 |
| codetools  | 0.2-20  |
| compiler   | 4.6.2   |
| datasets   | 4.6.2   |
| foreign    | 0.8-92  |
| graphics   | 4.6.2   |
| grDevices  | 4.6.2   |
| grid       | 4.6.2   |
| KernSmooth | 2.23-27 |
| lattice    | 0.23-1  |
| MASS       | 7.3-66  |
| Matrix     | 1.7-6   |
| methods    | 4.6.2   |
| mgcv       | 1.9-4   |
| nlme       | 3.1-171 |
| nnet       | 7.3-21  |
| parallel   | 4.6.2   |
| rpart      | 4.1.27  |
| spatial    | 7.3-19  |
| splines    | 4.6.2   |
| stats      | 4.6.2   |
| stats4     | 4.6.2   |
| survival   | 3.8-12  |
| tcltk      | 4.6.2   |
| tools      | 4.6.2   |
| utils      | 4.6.2   |
