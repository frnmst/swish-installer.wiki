<!--
Home.md

This file is part of swish-installer wiki.

Copyright (C) 2016 frnmst (Franco Masotti) <franco.masotti@student.unife.it>
Permission is granted to copy, distribute and/or modify this document
under the terms of the GNU Free Documentation License, Version 1.3
or any later version published by the Free Software Foundation;
with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts.
A copy of the license is included in the file "LICENSE".
-->

## Purpose

- The purpose of this repository is to handle the installation 
  and creation of serveral packages and helpers in order to 
  install [Cplint](https://github.com/friguzzi/cplint) 
  [on SWISH](https://github.com/friguzzi/swish) and the "vanilla" version of 
  [SWISH](https://github.com/SWI-Prolog/swish).

- The installation procedure of the whole system can be complex, 
  so a well organized wiki is better than sparse README files.

## Terminology used in this wiki

In order to understand this wiki correctly some terminology used here must be 
explained.

### Commands

`#` means that the command must be executed by `root`.

`$` means that the command must be executed by the current user.

### Directory listings 

When you see something like the following, it represents a directory listing of 
the first named directory:

    common
    ├── rserve-sandbox
    ├── swish
    └── swish-cplint

## Resources

All the following resources are needed to build a **complete** installation of 
*Cplint on SWISH* which includes `R` support:

- [SWI Prolog](http://www.swi-prolog.org/)
  - The core interpreter of Prolog.
  - [Developement](https://github.com/SWI-Prolog/swipl-devel) version is used 
    here.

- [SWISH](https://github.com/SWI-Prolog/swish)
  - A web browser interface for SWI Prolog for sharing code.
  - The [modified](https://github.com/friguzzi/swish) version by 
    [Fabrizio Riguzzi](https://github.com/friguzzi) is used here.
  - The ["vanilla" SWISH](https://github.com/SWI-Prolog/swish) package is also 
    provided here. This is a simplified version of the Cplint on SWISH package 
    (i.e: it does not have extra components).

- [Cplint](https://github.com/friguzzi/cplint)
  - A suite of programs for reasoning with probabilistic logic programs.

- [Rserve sandbox](https://github.com/JanWielemaker/rserve-sandbox)
  - A docker image that enables to use R in a secure way.
  - The [modified](https://github.com/frnmst/rserve-sandbox/tree/distro-package) 
    version by [Franco Masotti](https://github.com/frnmst) is used here.

- [Rserve client](https://github.com/JanWielemaker/rserve_client)
  - Useful to get access to Rserve sandbox.

## License notice

![GFDL logo](https://www.gnu.org/graphics/gfdl-logo-small.png)

All the wiki content is provided under the GFDLv1.3. For futher information 
clone this wiki and read the LICENSE page.
