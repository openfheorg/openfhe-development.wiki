# Welcome to the Palisade Wiki

Palisade is an open source project. We are pleased to announce that we are in the process of transitioning to fiscal sponsorship by [NumFOCUS.org](https://numfocus.org/). Please see our [PALISADE Governance document](https://gitlab.com/palisade/palisade-development/blob/master/Governance.md) for a listing of the various PALISADE teams and their responsibilities. Also see our [Code of Conduct](https://gitlab.com/palisade/palisade-development/blob/Code-of-conduct.md) for guidance on the responsibilities of our contributors and maintainers. 

This wiki is a collection of useful information for users. We welcome additional material from the community. Please send any suggestions, additional suggested documentation and general correspondence to

  * PALISADE Project contact@palisade-crypto.org

or

  * PALISADE Project Leads:
      * Kurt Rohloff krohloff@dualitytech.com, rohloff@njit.edu
      * Yuriy Polyakov ypolyakov@dualitytech.com
      * Dave Cousins dcousins@dualitytech.com


# PALISADE Introduction

PALISADE is a general lattice cryptography library that currently includes efficient implementations of the following lattice cryptography capabilities:
* Fully Homomorphic Encryption (FHE)
   * Brakerski/Fan-Vercauteren (BFV) scheme for integer arithmetic
   * Brakerski-Gentry-Vaikuntanathan (BGV) scheme for integer arithmetic
   * Cheon-Kim-Kim-Song (CKKS) scheme for real-number arithmetic
   * Ducas-Micciancio (FHEW) and Chillotti-Gama-Georgieva-Izabachene (TFHE) schemes for Boolean circuit evaluation
* Multi-Party Extensions of FHE (to support multi-key FHE)
   * Threshold FHE for BGV, BFV, and CKKS schemes
   * Proxy Re-Encryption for BGV, BFV, and CKKS schemes

Note as of version 1.11, the following features have been moved to their own repositories in the PALISADE group.
 
* Digital Signature (https://gitlab.com/palisade/palisade-signature)
* Identity-Based Encryption (https://gitlab.com/palisade/palisade-abe)
* Ciphertext-Policy Attribute-Based Encryption (https://gitlab.com/palisade/palisade-abe)

All the research prototypes for Key-Policy Attributed-Based Encryption and Program Obfuscation have been moved to https://gitlab.com/palisade/palisade-trapdoor)

PALISADE is a cross-platform C++11 library supporting Linux, Windows, and macOS. The supported compilers are g++ v6.1 or later and clang++ v6.0 or later.

The library also includes unit tests and sample application demos.

PALISADE is available under the BSD 2-clause license.

The library is based on modular architecture with the following layers:

* Math operations layer supporting low-level modular arithmetic, number theoretic transforms, and integer sampling.  This layer is implemented to be portable to multiple hardware computation substrates.
* Lattice operations layer supporting lattice operations, ring algebra, and lattice trapdoor sampling. 
* Crypto layer containing efficient implementations of lattice cryptography schemes.
* Encoding layer supporting multiple plaintext encodings for cryptographic schemes.

A major focus is on the usability of the schemes. For instance, all FHE schemes with packing use the same common API, and are implemented using runtime polymorphism.

PALISADE implements efficient Residue Number System (RNS) algorithms to achieve high performance for BGV, BFV, and CKKS, e.g., PALISADE was used as the library for a winning genome-wide association studies solution at iDASH'18. 

By default, the library is built without external dependencies. But the user is also provided options to add GMP/NTL and/or tcmalloc (thread sensitive memory allocation) third-party libraries if desired.

# Getting Started with PALISADE

To become familiar with PALISADE, we recommend that you review the following wiki articles:
1. [General (OS-independent) Build instructions](Build-instructions)
   1. [Building PALISADE in Linux](Instructions-for-building-PALISADE-in-Linux)
   2. [Building PALISADE in Windows](Instructions-for-building-PALISADE-in-Windows)
   3. [Building PALISADE in macOS](Instructions-for-building-PALISADE-in-macOS)
   4. [Customizing the builds using CMake/make flags](Use-of-CMake-in-PALISADE)
2. [Instructions for building C++ projects that use PALISADE](Instructions-for-building-user-projects-that-use-PALISADE)
2. [Explore the PALISADE library directory structure](Library-Directory-Structure)
3. [Use the PALISADE library](Use-The-Library)

To get familiar with the main API of PALISADE, we recommend looking at the code of the following examples:
   1. FHE for arithmetic over integers (BFV): 
       1. [Simple Code Example](https://gitlab.com/palisade/palisade-development/blob/master/src/pke/examples/simple-integers.cpp)
       2. [Simple Code Example with Serialization](https://gitlab.com/palisade/palisade-development/blob/master/src/pke/examples/simple-integers-serial.cpp)
   1. FHE for arithmetic over integers (BGV): 
       1. [Simple Code Example](https://gitlab.com/palisade/palisade-development/blob/master/src/pke/examples/simple-integers-bgvrns.cpp)
       2. [Simple Code Example with Serialization](https://gitlab.com/palisade/palisade-development/blob/master/src/pke/examples/simple-integers-serial-bgvrns.cpp)
   1. FHE for arithmetic over real numbers (CKKS):
       1. [Simple Code Example](https://gitlab.com/palisade/palisade-development/blob/master/src/pke/examples/simple-real-numbers.cpp)
       2. [Advanced Code Example](https://gitlab.com/palisade/palisade-development/blob/master/src/pke/examples/advanced-real-numbers.cpp)
       2. [Advanced Code Example for High-Precision CKKS](https://gitlab.com/palisade/palisade-development/blob/master/src/pke/examples/advanced-real-numbers-128.cpp)
   1. FHE for Boolean circuits (FHEW/TFHE):
       1. [Simple Code Example](https://gitlab.com/palisade/palisade-development/blob/master/src/binfhe/examples/boolean.cpp)
       2. [Code with JSON serialization](https://gitlab.com/palisade/palisade-development/blob/master/src/binfhe/examples/boolean-serial-json.cpp)
       3. [Code with Binary Serialization](https://gitlab.com/palisade/palisade-development/blob/master/src/binfhe/examples/boolean-serial-binary.cpp)
   1. Threshold FHE:
       1. [Code Example for BGV, BFV, and CKKS](https://gitlab.com/palisade/palisade-development/blob/master/src/pke/examples/threshold-fhe.cpp)

# Further Documentation
Documents and README.md files in the PALISADE repo tree:
1. [PALISADE User Manual](https://gitlab.com/palisade/palisade-development/blob/master/doc/palisade_manual.pdf) contains detailed descriptions of the PALISADE library and how to use it in applications
2. [PALISADE Webinars](https://palisade-crypto.org/webinars) are YouTube videos (recorded monthly) that introduce and and discuss latest news on PALISADE, homomorphic encryption, and applications of homomorphic encryption 
2. [PALISADE API](https://palisade.gitlab.io/palisade-development/classes.html) is the API documentation automatically generated using Doxygen
2. [PALISADE Release Notes](https://gitlab.com/palisade/palisade-development/blob/master/Release_Notes.md) are updates for every major and minor release
3. [Benchmarking PALISADE code](https://gitlab.com/palisade/palisade-development/-/blob/master/benchmark/src/README.md) in the ```benchmark``` directory
3. [Example Programs for the Public Key Encryption (PKE) Module](https://gitlab.com/palisade/palisade-development/blob/master/src/pke/examples/README.md) in the ```src/pke/examples``` directory
4. [The Palisade Lattice Layer](https://gitlab.com/palisade/palisade-development/blob/master/src/core/include/lattice/README.md) in the ```src/core/include/lattice``` directory
5. [Various Mathematical Backends for Multiprecision Arithmetic](https://gitlab.com/palisade/palisade-development/blob/master/src/core/include/math/README.md) in the ```src/core/include/math``` directory
6. [Discrete Gaussian Sampling implemented in PALISADE](https://gitlab.com/palisade/palisade-development/blob/master/src/core/include/math/SAMPLING_README.md) in the ```src/core/include/math``` directory


Wiki pages in ```doc/wiki```
1. This [Home page](Home)
3. [Publications on Lattice Crypto Scheme Implementations in PALISADE](Publications) 
3. [Known Issues](Known-Issues)
3. [CI Documentation](CI-Documentation)
7. [Exception Handling](Palisade-Exceptions)
8. [Frequently Asked Questions](Frequently-Asked-Questions)
9. [How To Rebase a Feature Branch from the Master Branch](How-to-rebase-your-branch-from-the-master-branch)

# Modifying and Improving PALISADE

We encourage you to modify and improve upon PALISADE. Please refer to the Contributing.md file for details on following our process for Major and Minor contributions, as well as discussions of our programming style requirements. [Contributing.md](https://gitlab.com/palisade/palisade-development/blob/master/Contributing.md).

* If you plan major modifications of PALISADE, please consult with us first, as PALISADE is a work in progress. This way you can make sure your additions will be consistent with the planned releases of PALISADE. It will also ensure that you base your changes on the most recent version of the development library.

* All additions to the released versions of PALISADE are subject to approval by the PALISADE governance team as outlined in the [PALISADE Governance document.](https://gitlab.com/palisade/palisade-development/blob/master/Governance.md)

# License Information

The PALISADE library uses the 2-clause BSD license which makes it easier for companies and other organizations to use the software and incorporate it into products without worry of entangling and distracting licensing issues.
  * [The PALISADE license can be seen here.](https://gitlab.com/palisade/palisade-development/blob/master/LICENSE)

# Thanks to Our Contributors

Up-to-date lists of the organizations that have contributed and/or used PALISADE and the organizations that sponsored PALISADE development are available at https://palisade-crypto.org/community/.

An up-to-date list of core and community developers who have contributed code or algorithms to PALISADE is provided in the [Contributors wiki article](palisade-contributors).

# How to Cite PALISADE

To cite PALISADE in academic papers, please use the following BibTeX entry. If a different (older) version is used, please update the release version and month/year using the date from https://gitlab.com/palisade/palisade-development/blob/master/Release_Notes.md

```
@misc{PALISADE,
    title = {{PALISADE} {L}attice {C}ryptography {L}ibrary (release 1.11.2)},
    howpublished =  {\url{https://palisade-crypto.org/}},
    month = May,
    year = 2021,
}
```

# Frequently Asked Questions

Please see the PALISADE [Frequently-Asked-Questions](Frequently-Asked-Questions) Page for a list of common issues and solutions.
<!--
# Other Wiki Pages

The following list of wiki pages may contain
material of experimental nature that may not be included in the master
branch. They are provided here for completeness. 

Note to PALISADE support team, we should occasionally scrub the
doc/wiki directory and ensure that we don't have any orphaned
pages. the following are orphaned.

* [How to Cross Compile for ETTIS boards (experimental branch)](Cross-Compiling-for-ETTIS)
/-->