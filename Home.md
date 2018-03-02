<meta http-equiv='Content-Type' content='text/html; charset=utf-8' />

Byfl documentation
==================

Introductory material
---------------------

  * [README file](https://github.com/lanl/Byfl/blob/master/README.md)
  * [Installation instructions](https://github.com/lanl/Byfl/blob/master/INSTALL.md)
  * [Usage instructions](Usage)

Usage examples
--------------

  * **NuT**: Monte Carlo neutrino-transport code
    * [Description of Byfl instrumentation](NuT-example)
    * [Spreadsheet of Byfl measurement output](https://docs.google.com/spreadsheets/d/1Z_RtTJGDiADKlaqdPUQdTvv6RGa2uiJovAS50OmyAko/edit?usp=sharing)
    * [Source code](https://github.com/lanl/NuT)
  * **SNAP**: SN (discrete ordinates) application proxy
    * [Description of Byfl instrumentation](SNAP-example)
    * [Spreadsheet of Byfl measurement output](https://docs.google.com/spreadsheets/d/1YYv2ZznFTjz7qr1VX46vU6yypkBMPrKC5LtmOBhOloQ/edit?usp=sharing)
    * [Source code](https://github.com/lanl/SNAP)

Compiler wrapper scripts
------------------------

These all contain pretty much the same information.  Take your pick.

  * [`bf-clang`](bf-clang) wraps the Clang C compiler.
  * [`bf-clang++`](bf-clang--) wraps the Clang C++ compiler.
  * [`bf-flang`](bf-flang) wraps the Flang Fortran compiler.
  * [`bf-gcc`](bf-gcc) wraps the GNU C compiler.
  * [`bf-g++`](bf-g--) wraps the GNU C++ compiler.
  * [`bf-gfortran`](bf-gfortran) wraps the GNU Fortran compiler.
  * [`bf-gccgo`](bf-gccgo) wraps the GNU Go compiler.

`bf-gcc`, `bf-g++`, `bf-gfortran`, and `bf-gccgo` all require the [DragonEgg](http://dragonegg.llvm.org/) plugin for GCC.  At the time of this writing (May 2015), DragonEgg appears to be a dead project; it doesn't work with newer GCC versions or newer LLVM versions.  Byfl doesn't install DragonEgg-based scripts unless it finds the DragonEgg plugin at configuration time so many of the scripts listed above will be absent from systems with newer GCC and LLVM installations.

In addition to the above, Byfl also provides more manual control of instrumentation via the following script:

  * [`bf-inst`](bf-inst) instruments LLVM bitcode produced by any compiler.

The idea is that you generate LLVM bitcode (e.g., the `-emit-llvm` option in Clang), pass it to `bf-inst`, and `bf-inst` instruments the code using Byfl, and writes a new LLVM bitcode file.

Output postprocessors
---------------------

Byfl programs generate a binary `.byfl` file as output.  The following programs convert `.byfl` files to various other formats:

  * [`bfbin2xmlss`](bfbin2xmlss) converts a `.byfl` file to a formatted <a href="https://msdn.microsoft.com/en-us/library/aa140066(office.10).aspx">XML Spreadsheet</a> spreadsheet that can be imported into LibreOffice Calc, Microsoft Excel 2003+, and Numbers for Mac.
  * [`bfbin2csv`](bfbin2csv) outputs a `.byfl` file in [comma-separated value](http://en.wikipedia.org/wiki/Comma-separated_values) format for ease of parsing
  * [`bfbin2sqlite3`](bfbin2sqlite3) converts a `.byfl` file to a [SQLite 3](http://www.sqlite.org/) database.  SQLite 3 databases are standalone files that can be used as is or imported into a heavyweight database management system.
  * [`bfbin2hdf5`](bfbin2hdf5) recodes a `.byfl` file in [HDF5](http://www.hdfgroup.org/HDF5/) format, a format often used for scientific data.
  * [`bfbin2hpctk`](bfbin2hpctk) generates an [HPCToolkit](http://www.hpctoolkit.org/) database from  a `.byfl` file's *Functions* table.  These databases can be loaded into the [hpcviewer](http://hpctoolkit.org/man/hpcviewer.html) GUI and compared side-by-side with non-Byfl-produced HPCToolkit databases. [![Screenshot](wiki/graphics/screenshot-icon.png "bfbin2hpctk screenshot")](graphics/hpcviewer.png)
  * [`bfbin2cgrind`](bfbin2cgrind) generates a [Callgrind](http://kcachegrind.sourceforge.net/) file from  a `.byfl` file's *Functions* table.  Callgrind files can be loaded into the [KCachegrind](http://kcachegrind.sourceforge.net/) GUI for visualization and analysis. [![Screenshot](wiki/graphics/screenshot-icon.png "bfbin2cgrind screenshot")](graphics/kcachegrind.png)

All of the above are implemented using a callback-based API that Byfl provides.  The API includes a single C function that parses a `.byfl` file and calls user-defined functions for each table, column header, and data value it encounters.  You can use the API to write your own `.byfl` output postprocessors:

  * [`bf_process_byfl_file`](bf_process_byfl_file)

[SWIG](http://www.swig.org/) wrappers are installed if SWIG is available.  These let you write `.byfl` postprocessors in a variety of scripting languages.  The SWIG version of the Byfl API is not based on callbacks because SWIG doesn't currently support callback functions.  The following example shows how to process a `.byfl` file from Python:

  * `bfbin2py` [installation instructions](bfbin2py) and [Python script](https://github.com/lanl/Byfl/blob/master/tools/postproc/bfbin2py.in)

Publications
------------

For now, this is the best paper to cite in research publications that refer to Byfl:

  * Scott Pakin and Patrick McCormick, "Hardware-independent application characterization". _2013 IEEE International Symposium on Workload Characterization (IISWC)_, Portland, Oregon, USA, 22-24 Sept. 2013, pp. 111–112. ISBN: 978-1-4799-0553-9, DOI: [10.1109/IISWC.2013.6704676](http://dx.doi.org/10.1109/IISWC.2013.6704676).

More Byfl-related publications can be found on the [Byfl publications](publications) page.

Current build status
--------------------

Byfl uses [Travis CI](https://travis-ci.org/) for a third-party check that the code builds cleanly.  The following is Byfl's current build status:

Byfl branch | Build status
----------- | ------------
[master](https://github.com/lanl/Byfl) | [![Build status for Byfl master](https://travis-ci.org/lanl/Byfl.svg?branch=master)](https://travis-ci.org/lanl/Byfl)
[llvm-5.0](https://github.com/lanl/Byfl/tree/llvm-5.0) | [![Build status for Byfl llvm-5.0](https://travis-ci.org/lanl/Byfl.svg?branch=llvm-5.0)](https://travis-ci.org/lanl/Byfl)
[llvm-4.0](https://github.com/lanl/Byfl/tree/llvm-4.0) | [![Build status for Byfl llvm-4.0](https://travis-ci.org/lanl/Byfl.svg?branch=llvm-4.0)](https://travis-ci.org/lanl/Byfl)
[llvm-3.9](https://github.com/lanl/Byfl/tree/llvm-3.9) | [![Build status for Byfl llvm-3.9](https://travis-ci.org/lanl/Byfl.svg?branch=llvm-3.9)](https://travis-ci.org/lanl/Byfl)
[llvm-3.8](https://github.com/lanl/Byfl/tree/llvm-3.8) | [![Build status for Byfl llvm-3.8](https://travis-ci.org/lanl/Byfl.svg?branch=llvm-3.8)](https://travis-ci.org/lanl/Byfl)
[llvm-3.7](https://github.com/lanl/Byfl/tree/llvm-3.7) | [![Build status for Byfl llvm-3.7](https://travis-ci.org/lanl/Byfl.svg?branch=llvm-3.7)](https://travis-ci.org/lanl/Byfl)
[llvm-3.6](https://github.com/lanl/Byfl/tree/llvm-3.6) | [![Build status for Byfl llvm-3.6](https://travis-ci.org/lanl/Byfl.svg?branch=llvm-3.6)](https://travis-ci.org/lanl/Byfl)
[llvm-3.5](https://github.com/lanl/Byfl/tree/llvm-3.5) | [![Build status for Byfl llvm-3.5](https://travis-ci.org/lanl/Byfl.svg?branch=llvm-3.5)](https://travis-ci.org/lanl/Byfl)
