# Name

bfbin2hpctk - convert Byfl output to an HPCToolkit database

# Synopsis

**bfbin2hpctk** _input\_file.byfl_

# Description

By default, applications instrumented with Byfl write measurement data
to a binary `.byfl` file.  **bfbin2hpctk** converts such files to an
HPCToolkit database, a directory containing an `experiment.xml` file
plus copies of all program source files.  These databases can be
viewed with the **hpcviewer** GUI.

**bfbin2hpctk** considers only the `Functions` table in the `.byfl`
file.  Consequently, applications should be instrumented with
**-bf-by-func** and, preferably, also **-bf-call-stack**.  (The latter
enables **hpcviewer** to present measurements hierarchically.)

# Options

**bfbin2hpctk** has no command-line options.  The program requires the
name of a `.byfl` file to read.

# Examples

Usage is simply

    $ bfbin2hpctk myprog.byfl

which produces a directory called `hpctoolkit-myprog-database`.  If
that directory already exists, **bfbin2hpctk** appends a number to the
end of the directory name to make it unique.

# See also

[hpcviewer](http://hpctoolkit.org/man/hpcviewer.html)(1),
[bfbin2cgrind](bfbin2cgrind)(1), [bfbin2csv](bfbin2csv)(1), [bfbin2hdf5](bfbin2hdf5)(1), [bfbin2sqlite3](bfbin2sqlite3)(1),
[bfbin2xmlss](bfbin2xmlss)(1), [bf-clang](bf-clang)(1), [bf-clang++](bf-clang++)(1), [bf-gcc](bf-gcc)(1), [bf-g++](bf-g++)(1),
[bf-gfortran](bf-gfortran)(1), [bf-gccgo](bf-gccgo)(1), [the Byfl home
page](https://github.com/losalamos/Byfl), [the HPCToolkit home
page](http://hpctoolkit.org/)

# Author

Scott Pakin, _pakin@lanl.gov_
