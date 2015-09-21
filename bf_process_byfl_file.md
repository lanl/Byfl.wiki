# Name

bf\_process\_byfl\_file - parse a Byfl binary output file

# Synopsis

```C
#include <byfl/bfbin.h>

void bf_process_byfl_file (const char *byfl_filename,
                           bfbin_callback_t *callback_list,
                           void *user_data,
                           int live_input);
```

Link with _-lbfbin_.

# Description

## Overview

Byfl-instrumented applications output detailed performance data to a
binary file (by default with a `.byfl` extension).  The
**bf\_process\_byfl\_file()** function simplifies the parsing of such
files for use in converting a `.byfl` file to a different format
(e.g., a database) or in processing the data directly (e.g., to
compute statistics or visualize patterns).

A `.byfl` file consists of multiple tables.  Each table has a name
and contains a number of rows and columns.  Each column has a name and
a data type that applies to every value in the column.  Rows are
anonymous.

There are current only three supported data types: unsigned 64-bit
integers, strings, and Booleans.

The Byfl binary output file format internally represents two types of
tables.  "Basic" tables store a complete column header (i.e., column 1
name, column 1 data type, column 2 name, column 2 data type, ...)
followed by zero or more rows of data.  "Key:value" tables alternate
column headers and data values (i.e., column 1 name, column 1 data
type, column 1 data, column 2 name, column 2 data type, column 2 data,
...) and represent exactly one row of data.  The reason for supporting
two types of data is for fast and easy generation of the `.byfl` file
by the Byfl run-time library.  **bf\_process\_byfl\_file()** hides this
distinction from the client program by always invoking all of the
column-header callback functions before any of the row-data callback
functions.

## Function arguments

**bf\_process\_byfl\_file()** presents a callback interface that invokes
specified functions for each element of a `.byfl` file (e.g., table,
column header, data element).  The _byfl\_filename_ argument specifies
the name of the `.byfl` file to parse.  The file will be read
sequentially so, if desired, it can be a named pipe instead of a
normal file.  _callback\_list_ specifies the set of callback functions
that **bf\_process\_byfl\_file()** can call.  It is of type
_bfbin\_callback\_t_, which is declared as follows:

```C
typedef struct {
  void (*error_cb)(void *user_data, const char *message);

  void (*table_begin_basic_cb)(void *user_data, const char *name);
  void (*table_end_basic_cb)(void *user_data);
  void (*table_begin_keyval_cb)(void *user_data, const char *name);
  void (*table_end_keyval_cb)(void *user_data);

  void (*column_begin_cb)(void *user_data);
  void (*column_uint64_cb)(void *user_data, const char *name);
  void (*column_string_cb)(void *user_data, const char *name);
  void (*column_bool_cb)(void *user_data, const char *name);
  void (*column_end_cb)(void *user_data);

  void (*row_begin_cb)(void *user_data);
  void (*data_uint64_cb)(void *user_data, uint64_t data);
  void (*data_string_cb)(void *user_data, const char *data);
  void (*data_bool_cb)(void *user_data, uint8_t data);
  void (*row_end_cb)(void *user_data);
} bfbin_callback_t;
```

The _user\_data_ argument is an arbitrary pointer that will
be passed to each callback function.  Client programs will typically
point _user\_data_ to a structure of local state information.

Finally, _live\_data_ is a Boolean that indicates what
**bf\_process\_byfl\_file()** should do upon encountering a premature end
of file.  If _live\_data_ is 0, **bf\_process\_byfl\_file()** invokes the
_error\_cb_ callback and aborts processing the `.byfl` file.  If
_live\_data_ is 1, **bf\_process\_byfl\_file()** waits until more data are
written to the `.byfl` file then continues processing the file.

## Callbacks

Any of the function pointers in **bf\_process\_byfl\_file()**'s
_callback\_list_ argument can be NULL.  In this case,
**bf\_process\_byfl\_file()** will not invoke a callback function for the
associated `.byfl` file element.

All callback functions receive as their first argument the pointer
passed to **bf\_process\_byfl\_file()**.

The following is a description of all of the callback functions in the
order they are invoked by **bf\_process\_byfl\_file()**:

- _table\_begin\_basic\_cb_
- _table\_begin\_keyval\_cb_

    One of these two callbacks, based on the internal table representation
    in the Byfi binary output file ("basic" or "key:value"), is invoked at
    the start of each table.  These callbacks are provided the name of the
    table (e.g., _Instruction mix_ or _Basic blocks_).  Typically,
    _table\_begin\_basic\_cb_ and _table\_begin\_keyval\_cb_ will point to the
    same callback function.  However, some client programs may wish to
    process the two tables differently.  For example, because a key:value
    table contains exactly one row, a client program might buffer the
    column header and data values and transpose these to output one "The
    value of _key_ is _value_" string per line of output.

- _column\_begin\_cb_

    This callback function is invoked at the start of the column-header
    definition.  It takes no arguments apart from _user\_data_.

- _column\_uint64\_cb_
- _column\_string\_cb_
- _column\_bool\_cb_

    One of these callbacks, based on the column's data type, is invoked
    for each column of the table.  The callback is provided a column name
    (e.g., _Floating-point operations_ or _Bytes stored_).

- _column\_end\_cb_

    This callback function is invoked after all column headers in the
    current table have been processed.  It takes no arguments apart from
    _user\_data_.

- _row\_begin\_cb_

    This callback function is invoked at the start of each row of data.
    It takes no arguments apart from _user\_data_.

- _row\_uint64\_cb_
- _row\_string\_cb_
- _row\_bool\_cb_

    One of these callbacks, based on the column's data type, is invoked
    for each element of the current table row.  The callback is provided
    the value that appears in the corresponding table cell: an unsigned
    64-bit integer, a NULL-terminated string, or a Boolean expressed as an
    unsigned 8-bit integer (0 for _false_ and 1 for _true_).

- _row\_end\_cb_

    This callback function is invoked after each row of a table has been
    processed.  It takes no arguments apart from _user\_data_.

- _table\_end\_basic\_cb_
- _table\_end\_keyval\_cb_

    One of these two callbacks, based on the internal table representation
    in the Byfi binary output file ("basic" or "key:value"), is invoked at
    the end of each table.  They signify that no more rows of data will
    be written to the current table.

- _error\_cb_

    If **bf\_process\_byfl\_file()** encounters any type of error during
    processing, it invokes the _error\_cb_ callback with an
    English-language string describing the error.
    **bf\_process\_byfl\_file()** then returns without processing the rest of
    the `.byfl` file.

# See also

[bfbin2cgrind](bfbin2cgrind)(1), [bfbin2hdf5](bfbin2hdf5)(1), [bfbin2csv](bfbin2csv)(1), [bfbin2sqlite3](bfbin2sqlite3)(1),
[bfbin2xmlss](bfbin2xmlss)(1), [bf-clang](bf-clang)(1), [bf-clang++](bf-clang++)(1), [bf-gcc](bf-gcc)(1), [bf-g++](bf-g++)(1),
[bf-gfortran](bf-gfortran)(1), [bf-gccgo](bf-gccgo)(1), [the Byfl home
page](https://github.com/losalamos/Byfl)

# Author

Scott Pakin, _pakin@lanl.gov_
