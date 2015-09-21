# Name

bfbin2xmlss - convert Byfl output to XML Spreadsheet format

# Synopsis

**bfbin2xmlss** _input\_file.byfl_ \[_output\_file.xml_\]

# Description

By default, applications instrumented with Byfl write measurement data
to a binary `.byfl` file.  **bfbin2xmlss** converts such files to
Microsoft Excel XML Spreadsheet 2003 format (henceforth, "XML
Spreadsheet").  XML Spreadsheet has been superseded by Office Open XML
(ECMA-376) but is represented by a simple, single, XML file, which is
more convenient to process (e.g., with XSLT).  LibreOffice Calc,
Microsoft Excel 2003+, and Numbers for Mac (and perhaps a few other
spreadsheet programs) can read XML Spreadsheet files directly.

# Options

**bfbin2xmlss** has no command-line options.  The program accepts the
name of a `.byfl` file to read and, optionally, an XML Spreadsheet
file to create.  If the latter is not specified, **bfbin2xmlss** will
write to the standard output device.

# Examples

The simplest usage is just

    $ bfbin2xmlss myprog.byfl myprog.xml

which produces `myprog.xml`.  This can then be loaded into various
spreadsheet programs.

If the `.byfl` file is expected to be used only to produce an XML
Spreadsheet file and then deleted, one can save time and disk space by
writing Byfl binary output to a named pipe and running **bfbin2xmlss**
on that named pipe:

    $ mkfifo myprog.pipe
    $ bfbin2xmlss myprog.pipe myprog.xml &
    $ env BF_BINOUT=myprog.pipe ./myprog
    $ rm myprog.pipe

# See also

[bfbin2cgrind](bfbin2cgrind)(1), [bfbin2csv](bfbin2csv)(1), [bfbin2hdf5](bfbin2hdf5)(1), [bfbin2hpctk](bfbin2hpctk)(1),
[bfbin2sqlite3](bfbin2sqlite3)(1), [bf-clang](bf-clang)(1), [bf-clang++](bf-clang++)(1), [bf-gcc](bf-gcc)(1), [bf-g++](bf-g++)(1),
[bf-gfortran](bf-gfortran)(1), [bf-gccgo](bf-gccgo)(1), [the Byfl home
page](https://github.com/losalamos/Byfl), [the XML Spreadsheet
Reference](http://msdn.microsoft.com/en-us/library/aa140066%28office.10%29.aspx)

# Author

Scott Pakin, _pakin@lanl.gov_
