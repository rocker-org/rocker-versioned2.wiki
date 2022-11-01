e2a4fc8df574
================
2022-11-01 03:14:28 Etc

- <a href="#image-info" id="toc-image-info">Image info</a>
  - <a href="#platforms" id="toc-platforms">Platforms</a>
- <a href="#installed-packages" id="toc-installed-packages">Installed
  packages</a>
  - <a href="#apt-packages" id="toc-apt-packages">apt packages</a>
  - <a href="#r-packages" id="toc-r-packages">R packages</a>

*This report was generated from
[`713610e`](https://github.com/rocker-org/rocker-versioned2/tree/713610ea4b1b8716d2297ec909b1a21553141e07),
and based on the amd64 architecture image.*

## Image info

| name          | value                                                                                                                                                                                                                |
|:--------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ImageID       | `sha256:e2a4fc8df574ca6feac515d9e09a5255bb4e37e100a87491ab9869aef7171c4a`                                                                                                                                            |
| RepoTags      | `rocker/r-ver:4`, `rocker/r-ver:4.2`, `rocker/r-ver:4.2.2`, `rocker/r-ver:latest`, `ghcr.io/rocker-org/r-ver:4`, `ghcr.io/rocker-org/r-ver:4.2`, `ghcr.io/rocker-org/r-ver:4.2.2`, `ghcr.io/rocker-org/r-ver:latest` |
| RepoDigests   | `rocker/r-ver@sha256:8fc484926cce24595dad9f380405325788a43f422a47d81d28379a831bbc2ec4`, `ghcr.io/rocker-org/r-ver@sha256:8fc484926cce24595dad9f380405325788a43f422a47d81d28379a831bbc2ec4`                           |
| ImageSource   | <https://github.com/rocker-org/rocker-versioned2>                                                                                                                                                                    |
| ImageRevision | 713610ea4b1b8716d2297ec909b1a21553141e07                                                                                                                                                                             |
| BaseImage     | `docker.io/library/ubuntu:jammy`                                                                                                                                                                                     |
| CreatedTime   | 2022-10-31T10:22:04.777812427Z                                                                                                                                                                                       |
| Size          | 833MB                                                                                                                                                                                                                |
| Env           | PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin, R_VERSION=4.2.2, R_HOME=/usr/local/lib/R, TZ=Etc/UTC, CRAN=<https://packagemanager.rstudio.com/cran/__linux__/jammy/latest>, LANG=en_US.UTF-8     |
| ExposedPorts  |                                                                                                                                                                                                                      |
| Entrypoint    |                                                                                                                                                                                                                      |
| Cmd           | \["R"\]                                                                                                                                                                                                              |

You can install this image with a command with a RepoDigests, like the
following:

``` shell
docker pull rocker/r-ver@sha256:8fc484926cce24595dad9f380405325788a43f422a47d81d28379a831bbc2ec4
```

### Platforms

This image was created by a multi-architecture build. The digests for
each platform are as follows.

| platform    | RepoDigests                                                                                        |
|:------------|:---------------------------------------------------------------------------------------------------|
| linux/amd64 | `docker.io/rocker/r-ver@sha256:9152e45b00de46ba25149d53df8031dbb48c9c5896b59db22cadc6c816d5c2a7`   |
| linux/arm64 | `docker.io/rocker/r-ver@sha256:1e6e4222919541c8e71d7761cab8fc739186ede4c894e20e085b5c796820f6e0`   |
| linux/amd64 | `ghcr.io/rocker-org/r-ver@sha256:9152e45b00de46ba25149d53df8031dbb48c9c5896b59db22cadc6c816d5c2a7` |
| linux/arm64 | `ghcr.io/rocker-org/r-ver@sha256:1e6e4222919541c8e71d7761cab8fc739186ede4c894e20e085b5c796820f6e0` |

## Installed packages

### apt packages

| package                   | version                                 |
|:--------------------------|:----------------------------------------|
| adduser                   | 3.118ubuntu5                            |
| apt                       | 2.4.8                                   |
| base-files                | 12ubuntu4.2                             |
| base-passwd               | 3.5.52build1                            |
| bash                      | 5.1-6ubuntu1                            |
| bash-completion           | 1:2.11-5ubuntu1                         |
| binutils                  | 2.38-4ubuntu2                           |
| binutils-common           | 2.38-4ubuntu2                           |
| binutils-x86-64-linux-gnu | 2.38-4ubuntu2                           |
| bsdutils                  | 1:2.37.2-4ubuntu3                       |
| ca-certificates           | 20211016                                |
| ca-certificates-java      | 20190909                                |
| coreutils                 | 8.32-4.1ubuntu1                         |
| cpp                       | 4:11.2.0-1ubuntu1                       |
| cpp-11                    | 11.3.0-1ubuntu1\~22.04                  |
| dash                      | 0.5.11+git20210903+057cd650a4ed-3build1 |
| debconf                   | 1.5.79ubuntu1                           |
| debianutils               | 5.5-1ubuntu2                            |
| diffutils                 | 1:3.8-0ubuntu2                          |
| dirmngr                   | 2.2.27-3ubuntu2.1                       |
| distro-info-data          | 0.52ubuntu0.1                           |
| dpkg                      | 1.21.1ubuntu2.1                         |
| e2fsprogs                 | 1.46.5-2ubuntu1.1                       |
| file                      | 1:5.41-3                                |
| findutils                 | 4.8.0-1ubuntu3                          |
| fontconfig                | 2.13.1-4.2ubuntu5                       |
| fontconfig-config         | 2.13.1-4.2ubuntu5                       |
| fonts-lmodern             | 2.004.5-6.1                             |
| fonts-texgyre             | 20180621-3.1                            |
| freeglut3                 | 2.8.1-6                                 |
| g++                       | 4:11.2.0-1ubuntu1                       |
| g++-11                    | 11.3.0-1ubuntu1\~22.04                  |
| gcc                       | 4:11.2.0-1ubuntu1                       |
| gcc-11                    | 11.3.0-1ubuntu1\~22.04                  |
| gcc-11-base               | 11.3.0-1ubuntu1\~22.04                  |
| gcc-12-base               | 12.1.0-2ubuntu1\~22.04                  |
| gfortran                  | 4:11.2.0-1ubuntu1                       |
| gfortran-11               | 11.3.0-1ubuntu1\~22.04                  |
| gpg-agent                 | 2.2.27-3ubuntu2.1                       |
| gpgv                      | 2.2.27-3ubuntu2.1                       |
| grep                      | 3.7-1build1                             |
| gsfonts                   | 1:8.11+urwcyr1.0.7\~pre44-4.5           |
| gzip                      | 1.10-4ubuntu4.1                         |
| hostname                  | 3.23ubuntu2                             |
| init-system-helpers       | 1.62                                    |
| java-common               | 0.72build2                              |
| libacl1                   | 2.3.1-1                                 |
| libapt-pkg6.0             | 2.4.8                                   |
| libasan6                  | 11.3.0-1ubuntu1\~22.04                  |
| libatomic1                | 12.1.0-2ubuntu1\~22.04                  |
| libattr1                  | 1:2.5.1-1build1                         |
| libaudit-common           | 1:3.0.7-1build1                         |
| libaudit1                 | 1:3.0.7-1build1                         |
| libbinutils               | 2.38-4ubuntu2                           |
| libblas-dev               | 3.10.0-2ubuntu1                         |
| libblas3                  | 3.10.0-2ubuntu1                         |
| libblkid1                 | 2.37.2-4ubuntu3                         |
| libbrotli1                | 1.0.9-2build6                           |
| libbsd0                   | 0.11.5-1                                |
| libbz2-1.0                | 1.0.8-5build1                           |
| libbz2-ocaml              | 0.7.0-1build1                           |
| libc-bin                  | 2.35-0ubuntu3.1                         |
| libc-dev-bin              | 2.35-0ubuntu3.1                         |
| libc6                     | 2.35-0ubuntu3.1                         |
| libc6-dev                 | 2.35-0ubuntu3.1                         |
| libcairo2                 | 1.16.0-5ubuntu2                         |
| libcap-ng0                | 0.7.9-2.2build3                         |
| libcap2                   | 1:2.44-1build3                          |
| libcc1-0                  | 12.1.0-2ubuntu1\~22.04                  |
| libcom-err2               | 1.46.5-2ubuntu1.1                       |
| libcrypt-dev              | 1:4.4.27-1                              |
| libcrypt1                 | 1:4.4.27-1                              |
| libctf-nobfd0             | 2.38-4ubuntu2                           |
| libctf0                   | 2.38-4ubuntu2                           |
| libcurl4                  | 7.81.0-1ubuntu1.6                       |
| libdatrie1                | 0.2.13-2                                |
| libdb5.3                  | 5.3.28+dfsg1-0.8ubuntu3                 |
| libdebconfclient0         | 0.261ubuntu1                            |
| libdeflate0               | 1.10-2                                  |
| libdrm-amdgpu1            | 2.4.110-1ubuntu1                        |
| libdrm-common             | 2.4.110-1ubuntu1                        |
| libdrm-nouveau2           | 2.4.110-1ubuntu1                        |
| libdrm-radeon1            | 2.4.110-1ubuntu1                        |
| libdrm2                   | 2.4.110-1ubuntu1                        |
| libedit2                  | 3.1-20210910-1build1                    |
| libelf1                   | 0.186-1build1                           |
| libexpat1                 | 2.4.7-1                                 |
| libext2fs2                | 1.46.5-2ubuntu1.1                       |
| libfakeroot               | 1.28-1ubuntu1                           |
| libffi8                   | 3.4.2-4                                 |
| libfindlib-ocaml          | 1.9.1-1build2                           |
| libfontconfig1            | 2.13.1-4.2ubuntu5                       |
| libfreetype6              | 2.11.1+dfsg-1ubuntu0.1                  |
| libfribidi0               | 1.0.8-2ubuntu3.1                        |
| libgcc-11-dev             | 11.3.0-1ubuntu1\~22.04                  |
| libgcc-s1                 | 12.1.0-2ubuntu1\~22.04                  |
| libgcrypt20               | 1.9.4-3ubuntu3                          |
| libgfortran-11-dev        | 11.3.0-1ubuntu1\~22.04                  |
| libgfortran5              | 12.1.0-2ubuntu1\~22.04                  |
| libgl1                    | 1.4.0-1                                 |
| libgl1-mesa-dri           | 22.0.5-0ubuntu0.1                       |
| libglapi-mesa             | 22.0.5-0ubuntu0.1                       |
| libglib2.0-0              | 2.72.1-1                                |
| libglib2.0-data           | 2.72.1-1                                |
| libglvnd0                 | 1.4.0-1                                 |
| libglx-mesa0              | 22.0.5-0ubuntu0.1                       |
| libglx0                   | 1.4.0-1                                 |
| libgmp10                  | 2:6.2.1+dfsg-3ubuntu1                   |
| libgnutls30               | 3.7.3-4ubuntu1.1                        |
| libgomp1                  | 12.1.0-2ubuntu1\~22.04                  |
| libgpg-error0             | 1.43-3                                  |
| libgraphite2-3            | 1.3.14-1build2                          |
| libgssapi-krb5-2          | 1.19.2-2                                |
| libharfbuzz0b             | 2.7.4-1ubuntu3.1                        |
| libhogweed6               | 3.7.3-1build2                           |
| libicu70                  | 70.1-2                                  |
| libidn2-0                 | 2.3.2-2build1                           |
| libisl23                  | 0.24-2build1                            |
| libitm1                   | 12.1.0-2ubuntu1\~22.04                  |
| libjbig0                  | 2.1-3.1build3                           |
| libjpeg-turbo-progs       | 2.1.2-0ubuntu1                          |
| libjpeg-turbo-test        | 2.1.2-0ubuntu1                          |
| libjpeg-turbo8            | 2.1.2-0ubuntu1                          |
| libjpeg-turbo8-dbg        | 2.1.2-0ubuntu1                          |
| libjpeg-turbo8-dev        | 2.1.2-0ubuntu1                          |
| libjpeg8                  | 8c-2ubuntu10                            |
| libjs-jquery              | 3.6.0+dfsg+\~3.5.13-1                   |
| libk5crypto3              | 1.19.2-2                                |
| libkeyutils1              | 1.6.1-2ubuntu3                          |
| libkrb5-3                 | 1.19.2-2                                |
| libkrb5support0           | 1.19.2-2                                |
| liblapack-dev             | 3.10.0-2ubuntu1                         |
| liblapack3                | 3.10.0-2ubuntu1                         |
| libldap-2.5-0             | 2.5.13+dfsg-0ubuntu0.22.04.1            |
| libllvm13                 | 1:13.0.1-2ubuntu2.1                     |
| liblsan0                  | 12.1.0-2ubuntu1\~22.04                  |
| liblz4-1                  | 1.9.3-2build2                           |
| liblzma-doc               | 5.2.5-2ubuntu1                          |
| liblzma5                  | 5.2.5-2ubuntu1                          |
| libmagic-mgc              | 1:5.41-3                                |
| libmagic1                 | 1:5.41-3                                |
| libmd0                    | 1.0.4-1build1                           |
| libmount1                 | 2.37.2-4ubuntu3                         |
| libmpc3                   | 1.2.1-2build1                           |
| libmpdec3                 | 2.5.1-2build2                           |
| libmpfr6                  | 4.1.0-3build3                           |
| libncurses6               | 6.3-2                                   |
| libncursesw6              | 6.3-2                                   |
| libnettle8                | 3.7.3-1build2                           |
| libnghttp2-14             | 1.43.0-1build3                          |
| libnsl-dev                | 1.3.0-2build2                           |
| libnsl2                   | 1.3.0-2build2                           |
| libopenblas-dev           | 0.3.20+ds-1                             |
| libopenblas-pthread-dev   | 0.3.20+ds-1                             |
| libopenblas0              | 0.3.20+ds-1                             |
| libopenblas0-pthread      | 0.3.20+ds-1                             |
| libp11-kit0               | 0.24.0-6build1                          |
| libpam-modules            | 1.4.0-11ubuntu2                         |
| libpam-modules-bin        | 1.4.0-11ubuntu2                         |
| libpam-runtime            | 1.4.0-11ubuntu2                         |
| libpam0g                  | 1.4.0-11ubuntu2                         |
| libpango-1.0-0            | 1.50.6+ds-2                             |
| libpangocairo-1.0-0       | 1.50.6+ds-2                             |
| libpangoft2-1.0-0         | 1.50.6+ds-2                             |
| libpaper1                 | 1.1.28build2                            |
| libpcre2-16-0             | 10.39-3ubuntu0.1                        |
| libpcre2-32-0             | 10.39-3ubuntu0.1                        |
| libpcre2-8-0              | 10.39-3ubuntu0.1                        |
| libpcre2-posix3           | 10.39-3ubuntu0.1                        |
| libpcre3                  | 2:8.39-13ubuntu0.22.04.1                |
| libpixman-1-0             | 0.40.0-1build4                          |
| libpng16-16               | 1.6.37-3build5                          |
| libprocps8                | 2:3.3.17-6ubuntu2                       |
| libpsl5                   | 0.21.0-1.2build2                        |
| libpython3-stdlib         | 3.10.6-1\~22.04                         |
| libpython3.10-minimal     | 3.10.6-1\~22.04                         |
| libpython3.10-stdlib      | 3.10.6-1\~22.04                         |
| libquadmath0              | 12.1.0-2ubuntu1\~22.04                  |
| libreadline8              | 8.1.2-1                                 |
| librtmp1                  | 2.4+20151223.gitfa8646d.1-2build4       |
| libsasl2-2                | 2.1.27+dfsg2-3ubuntu1                   |
| libsasl2-modules-db       | 2.1.27+dfsg2-3ubuntu1                   |
| libseccomp2               | 2.5.3-2ubuntu2                          |
| libselinux1               | 3.3-1build2                             |
| libsemanage-common        | 3.3-1build2                             |
| libsemanage2              | 3.3-1build2                             |
| libsensors-config         | 1:3.6.0-7ubuntu1                        |
| libsensors5               | 1:3.6.0-7ubuntu1                        |
| libsepol2                 | 3.3-1build1                             |
| libsmartcols1             | 2.37.2-4ubuntu3                         |
| libsqlite3-0              | 3.37.2-2                                |
| libss2                    | 1.46.5-2ubuntu1.1                       |
| libssh-4                  | 0.9.6-2build1                           |
| libssl3                   | 3.0.2-0ubuntu1.6                        |
| libstdc++-11-dev          | 11.3.0-1ubuntu1\~22.04                  |
| libstdc++6                | 12.1.0-2ubuntu1\~22.04                  |
| libsystemd0               | 249.11-0ubuntu3.6                       |
| libtasn1-6                | 4.18.0-4build1                          |
| libthai-data              | 0.1.29-1build1                          |
| libthai0                  | 0.1.29-1build1                          |
| libtiff-doc               | 4.3.0-6ubuntu0.1                        |
| libtiff-opengl            | 4.3.0-6ubuntu0.1                        |
| libtiff-tools             | 4.3.0-6ubuntu0.1                        |
| libtiff5                  | 4.3.0-6ubuntu0.1                        |
| libtiffxx5                | 4.3.0-6ubuntu0.1                        |
| libtinfo6                 | 6.3-2                                   |
| libtirpc-common           | 1.3.2-2ubuntu0.1                        |
| libtirpc-dev              | 1.3.2-2ubuntu0.1                        |
| libtirpc3                 | 1.3.2-2ubuntu0.1                        |
| libtsan0                  | 11.3.0-1ubuntu1\~22.04                  |
| libturbojpeg              | 2.1.2-0ubuntu1                          |
| libubsan1                 | 12.1.0-2ubuntu1\~22.04                  |
| libudev1                  | 249.11-0ubuntu3.6                       |
| libunistring2             | 1.0-1                                   |
| libuuid1                  | 2.37.2-4ubuntu3                         |
| libvulkan1                | 1.3.204.1-2                             |
| libwebp7                  | 1.2.2-2                                 |
| libx11-6                  | 2:1.7.5-1                               |
| libx11-data               | 2:1.7.5-1                               |
| libx11-xcb1               | 2:1.7.5-1                               |
| libxau6                   | 1:1.0.9-1build5                         |
| libxcb-dri2-0             | 1.14-3ubuntu3                           |
| libxcb-dri3-0             | 1.14-3ubuntu3                           |
| libxcb-glx0               | 1.14-3ubuntu3                           |
| libxcb-present0           | 1.14-3ubuntu3                           |
| libxcb-render0            | 1.14-3ubuntu3                           |
| libxcb-shm0               | 1.14-3ubuntu3                           |
| libxcb-sync1              | 1.14-3ubuntu3                           |
| libxcb-xfixes0            | 1.14-3ubuntu3                           |
| libxcb1                   | 1.14-3ubuntu3                           |
| libxdmcp6                 | 1:1.1.3-0ubuntu5                        |
| libxext6                  | 2:1.3.4-1build1                         |
| libxfixes3                | 1:6.0.0-1                               |
| libxi6                    | 2:1.8-1build1                           |
| libxml2                   | 2.9.13+dfsg-1ubuntu0.1                  |
| libxrender1               | 1:0.9.10-1build4                        |
| libxshmfence1             | 1.3-1build4                             |
| libxxf86vm1               | 1:1.1.4-1build3                         |
| libxxhash0                | 0.8.1-1                                 |
| libzstd1                  | 1.4.8+dfsg-3build1                      |
| linux-libc-dev            | 5.15.0-52.58                            |
| lmodern                   | 2.004.5-6.1                             |
| locales                   | 2.35-0ubuntu3.1                         |
| login                     | 1:4.8.1-2ubuntu2                        |
| logsave                   | 1.46.5-2ubuntu1.1                       |
| lsb-base                  | 11.1.0ubuntu4                           |
| lsb-release               | 11.1.0ubuntu4                           |
| make                      | 4.3-4.1build1                           |
| mawk                      | 1.3.4.20200120-3                        |
| media-types               | 7.0.0                                   |
| mount                     | 2.37.2-4ubuntu3                         |
| ncurses-base              | 6.3-2                                   |
| ncurses-bin               | 6.3-2                                   |
| netbase                   | 6.3                                     |
| ocaml-base                | 4.13.1-3ubuntu1                         |
| openjdk-11-jre-headless   | 11.0.16+8-0ubuntu1\~22.04               |
| openssl                   | 3.0.2-0ubuntu1.6                        |
| passwd                    | 1:4.8.1-2ubuntu2                        |
| perl-base                 | 5.34.0-3ubuntu1.1                       |
| preview-latex-style       | 12.2-1ubuntu1                           |
| procps                    | 2:3.3.17-6ubuntu2                       |
| python3                   | 3.10.6-1\~22.04                         |
| python3-minimal           | 3.10.6-1\~22.04                         |
| python3.10                | 3.10.6-1\~22.04                         |
| python3.10-minimal        | 3.10.6-1\~22.04                         |
| readline-common           | 8.1.2-1                                 |
| rpcsvc-proto              | 1.4.2-0ubuntu6                          |
| sed                       | 4.8-1ubuntu2                            |
| sensible-utils            | 0.0.17                                  |
| sysvinit-utils            | 3.01-1ubuntu1                           |
| tar                       | 1.34+dfsg-1build3                       |
| tcl8.6                    | 8.6.12+dfsg-1build1                     |
| tex-common                | 6.17                                    |
| tk8.6                     | 8.6.12-1build1                          |
| tzdata                    | 2022e-0ubuntu0.22.04.0                  |
| ubuntu-keyring            | 2021.03.26                              |
| ucf                       | 3.0043                                  |
| unzip                     | 6.0-26ubuntu3.1                         |
| usrmerge                  | 25ubuntu2                               |
| util-linux                | 2.37.2-4ubuntu3                         |
| x11-common                | 1:7.7+23ubuntu2                         |
| xfonts-utils              | 1:7.7+6build2                           |
| zip                       | 3.0-12build2                            |
| zlib1g                    | 1:1.2.11.dfsg-2ubuntu9.2                |

### R packages

| package    | version  |
|:-----------|:---------|
| docopt     | 0.7.1    |
| littler    | 0.3.16   |
| base       | 4.2.2    |
| boot       | 1.3-28   |
| class      | 7.3-20   |
| cluster    | 2.1.4    |
| codetools  | 0.2-18   |
| compiler   | 4.2.2    |
| datasets   | 4.2.2    |
| foreign    | 0.8-83   |
| graphics   | 4.2.2    |
| grDevices  | 4.2.2    |
| grid       | 4.2.2    |
| KernSmooth | 2.23-20  |
| lattice    | 0.20-45  |
| MASS       | 7.3-58.1 |
| Matrix     | 1.5-1    |
| methods    | 4.2.2    |
| mgcv       | 1.8-41   |
| nlme       | 3.1-160  |
| nnet       | 7.3-18   |
| parallel   | 4.2.2    |
| rpart      | 4.1.19   |
| spatial    | 7.3-15   |
| splines    | 4.2.2    |
| stats      | 4.2.2    |
| stats4     | 4.2.2    |
| survival   | 3.4-0    |
| tcltk      | 4.2.2    |
| tools      | 4.2.2    |
| utils      | 4.2.2    |
