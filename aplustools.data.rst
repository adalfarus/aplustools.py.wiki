
aplustools.data package
***********************


Submodules
==========


aplustools.data.bintools module
===============================

TBA

**class aplustools.data.bintools.BitBuffer**

    Bases: ``object``

    A class that handles efficient reading and manipulation of a
    bit-level buffer from a stream of bytes. It maintains internal
    state to track byte and bit positions and allows extracting
    arbitrary numbers of bits or sequences of bit values.

    **__init__() -> None**

    **disregard(bit_count: int | None = None) -> None**

        Moves the disregard pointer forward by *bit_count* bits, or to
        the start of the next byte if *bit_count* is None.


        Parameters:
        -----------

        bit_count : int, optional
            The number of bits to disregard. If not provided, the
            pointer will move to the next byte boundary.


        Notes:
        ------

        This method allows skipping a number of bits, either a
        specific count or until the next byte boundary. It also
        ensures that the disregard operation does not exceed the
        buffer length.

    **get(bit_count: int) -> int**

        Extracts *bit_count* bits from the buffer and returns them as
        an integer.


        Parameters:
        -----------

        bit_count : int
            The number of bits to extract from the buffer.


        Returns:
        --------

        int:
            The value of the extracted bits as an integer.


        Raises:
        -------

        ValueError:
            If the buffer does not contain enough bits to extract.


        Notes:
        ------

        This method processes the buffer bit by bit, extracting the
        specified number of bits efficiently. It adjusts the internal
        bit and byte pointers after each extraction, ensuring
        subsequent reads will be properly aligned.

    **get_multiple(n: int, bit_count: int) -> list[int]**

        Extracts *n* values, each of *bit_count* bits, and returns
        them as a list of integers.


        Parameters:
        -----------

        n : int
            The number of values to extract.

        bit_count : int
            The number of bits per value to extract from the buffer.


        Returns:
        --------

        list[int]:
            A list of integers representing the extracted *n* values,
            each consisting of *bit_count* bits.


        Raises:
        -------

        ValueError:
            If the buffer does not contain enough bits to extract all
            requested values.


        Notes:
        ------

        This method is similar to *get()*, but it processes multiple
        values at once. It efficiently extracts *n* values by looping
        over the buffer and adjusting the internal pointers to ensure
        proper bit alignment.

    **read(f, count: int) -> None**

        Reads *count* bytes from a file-like object *f* and appends
        them to the internal buffer. The buffer grows as new bytes are
        added.


        Parameters:
        -----------

        f : file-like object
            The file-like object to read data from. Must have a
            *read()* method.

        count : int
            The number of bytes to read from the object and append to
            the buffer.


        Notes:
        ------

        This method appends data to the existing buffer without
        resetting any pointers. It is intended to accumulate data as
        needed for future bit-level extractions.

**class aplustools.data.bintools.CNumStorage(debug: bool = False)**

    Bases: ``object``

    CompressedNumberStorage for efficiently storing and handling
    integer arrays. Numbers are grouped based on their bit length to
    optimize storage space.

    By default negatives are not storable and will result in strange
    positive values.

    Technically any other class than ints can be stored but the
    methods to_bytes(), equality operators, bit_length() that scale
    with the equality operators (we are using max() to know the
    biggest bit size in a list) need to be implemented. You’d also
    need to subclass this class and change load() to load the bytes
    into your custom class.


    Attributes:
    -----------

    _groups : list[tuple[int, int]]
        A list of tuples where each tuple contains the bit length and
        index of the corresponding number group.

    _numbers : list[list[int] | None]
        A list where each element is a list of numbers grouped by bit
        length. Some entries may be None if groups have been merged.

    debug : bool
        A flag to enable or disable debugging messages during
        processing.

    **__init__(debug: bool = False) -> None**

    **add_numbers(numbers: Iterable[int]) -> None**

        Adds numbers from an iterable and groups them by their bit
        length, preserving the order.


        Parameters:
        ~~~~~~~~~~~

        numbers : iterable of int
            A collection of integers to be added to the storage.


        Notes:
        ~~~~~~

        This method groups numbers based on their bit length. If the
        bit length of a new number matches the last group’s bit
        length, it is added to that group; otherwise, a new group is
        created.

    **add_numbers_unorganized(numbers: list[int]) -> None**

        Adds a list of numbers as its own group, regardless of their
        bit length.


        Parameters:
        ~~~~~~~~~~~

        numbers : list of int
            A list of integers to be added as a single group.


        Notes:
        ~~~~~~

        This method creates a new group for the given list of numbers.
        It is useful when numbers do not need to be grouped by bit
        length, or when separation between sets of numbers is desired.

    **adjust_groups(max_group_count: int = 5, multiple_of: Literal[2,
    4, 8] | None = None) -> None**

        Merges groups to reduce the total number of groups, optimizing
        for storage efficiency.


        Parameters:
        ~~~~~~~~~~~

        max_group_count : int, optional
            The maximum number of groups allowed after merging
            (default is 5).

        multiple_of : Literal[2, 4, 8], optional
            If specified, the bit lengths of the groups will be
            adjusted to be a multiple of this value.


        Notes:
        ~~~~~~

        This method merges groups intelligently by analyzing space
        loss when merging. It attempts to minimize the number of
        groups while optimizing space efficiency. If the *multiple_of*
        parameter is provided, the resulting bit lengths are adjusted
        to the nearest multiple of the specified value.

    **create_optimal_groups() -> None**

        Creates space-optimal groups based on the bit length of the
        numbers.


        Notes:
        ~~~~~~

        This method ensures that the numbers are grouped optimally by
        their bit lengths, minimizing the storage space required. It
        is automatically done when adding numbers, but can be manually
        invoked if numbers are added unorganized.

    **get_groups() -> list[tuple[int, int]]**

        Returns the list of groups, where each group is a tuple
        containing the bit length and the index of the corresponding
        number group.


        Returns:
        ~~~~~~~~

        list[tuple[int, int]]:
            A list of tuples representing the groups, where each tuple
            contains the bit length of the group and the index to the
            corresponding number list in *_numbers*.


        Notes:
        ~~~~~~

        This method provides a structured overview of the stored
        groups, including their bit lengths and their indices within
        the *_numbers* attribute.

    **get_numbers() -> list[list[int] | None]**

        Returns the internal list of number groups.


        Returns:
        ~~~~~~~~

        list[list[int] | None]:
            The internal list of number groups. Each element
            corresponds to a group of numbers and can be accessed by
            its group index.


        Notes:
        ~~~~~~

        This method provides direct access to the internal *_numbers*
        attribute, allowing for inspection of the number groups based
        on their indices. Some entries may be *None* if groups have
        been merged.

    **get_numbers_list() -> list[int]**

        Returns a flattened list of all numbers stored in the
        instance.


        Returns:
        ~~~~~~~~

        list[int]:
            A single list containing all numbers stored in the
            instance, regardless of grouping.


        Notes:
        ~~~~~~

        This method flattens the number groups into a single list,
        removing *None* values from merged groups, and returns the
        complete list of stored numbers.

    **get_total_number_of_numbers() -> int**

        Returns the total number of elements (numbers) stored in this
        CNumStorage instance.


        Returns:
        ~~~~~~~~

        int:
            The total number of numbers stored across all groups.


        Notes:
        ~~~~~~

        This method sums up the lengths of all the number groups to
        determine how many numbers are stored in the instance.

    **get_total_size() -> int**

        Returns the total size of all stored numbers in bits.


        Returns:
        ~~~~~~~~

        int:
            The total number of bits required to store all the numbers
            in the instance.


        Notes:
        ~~~~~~

        This method calculates the total number of bits required for
        all the numbers stored in the instance. It does not account
        for metadata or buffer overheads.

    **load(from_: str) -> None**

        Loads the number groups from a binary file.


        Parameters:
        ~~~~~~~~~~~

        from_ : str
            The path to the file from which the data will be loaded.


        Notes:
        ~~~~~~

        This method reads the compressed number groups from a file and
        reconstructs the number groups by decompressing the bit-level
        data.

    **merge_groups(merge_group: int, into_group: int,
    overwrite_bit_len: int | None = None) -> None**

        Merges two groups of numbers into one, updating the group bit
        length if necessary.


        Parameters:
        ~~~~~~~~~~~

        merge_group : int
            Index of the group that will be merged.

        into_group : int
            Index of the group to merge into.

        overwrite_bit_len : int, optional
            If provided, this bit length will overwrite the bit length
            of the merged group.


        Notes:
        ~~~~~~

        This method is useful for reducing the number of groups by
        merging them based on criteria such as their bit lengths and
        sizes. The merging strategy can be customized by setting
        *merge_into* and *overwrite_bit_len*.

    **save(to: str) -> None**

        Saves the number groups to a binary file.


        Parameters:
        ~~~~~~~~~~~

        to : str
            The path to the file where the data will be saved.


        Notes:
        ~~~~~~

        The numbers are stored in groups, with each group’s metadata
        (bit length, group size) written to the file, followed by the
        compressed bit-level representation of the numbers.

**aplustools.data.bintools.bit_length(data: int | float | str) ->
int**

    Calculate the number of bits required to represent the given data.

    :Parameters:
        **data** – The data to calculate bit length for. Can be an
        int, float, or str.

    :Returns:
        The total number of bits required to represent the input data.

**aplustools.data.bintools.bits(bytes_like: bytes | bytearray,
return_str: bool = False) -> list[Any] | str**

    Convert bytes or bytearray to a list or string of binary
    representations.

    :Parameters:
        *   **bytes_like** (*bytes** | **bytearray*) – The byte
            sequence to convert.

        *   **return_str** (*bool**, **optional*) – If True, return as
            a single concatenated string.

    :Returns:
        List of binary strings, or a single concatenated binary
        string.

    :Return type:
        list | str

**aplustools.data.bintools.bits_to_human_readable(size: int | float)
-> str**

    Convert bits to a human-readable string using SI units.

    :Parameters:
        **size** (*int** | **float*) – The size in bits.

    :Returns:
        The size formatted as a human-readable string (e.g., “1.00
        Mbps”).

    :Return type:
        str

**aplustools.data.bintools.bytes_length(data: int | float | str) ->
int**

    Calculate the number of bytes required to represent the given
    data.

    :Parameters:
        **data** – The data to calculate byte length for. Can be an
        int, float, or str.

    :Returns:
        The total number of bytes required to represent the input
        data.

**aplustools.data.bintools.bytes_to_human_readable_binary_iec(size:
int | float) -> str**

    Convert bytes to a human-readable binary string using IEC units.

    :Parameters:
        **size** (*int** | **float*) – The size in bytes.

    :Returns:
        The size formatted as a human-readable string (e.g., “1.00
        MiB”).

    :Return type:
        str

**aplustools.data.bintools.bytes_to_human_readable_decimal_si(size:
int | float) -> str**

    Convert bytes to a human-readable string using decimal SI units.

    :Parameters:
        **size** (*int** | **float*) – The size in bytes.

    :Returns:
        The size formatted as a human-readable string (e.g., “1.00
        MB”).

    :Return type:
        str

**aplustools.data.bintools.decode_float(bytes_like: bytes, precision:
Literal['half', 'single', 'double', 'quad'] = 'single') -> float**

    Decode bytes into a floating-point number with variable precision.

    This function converts a byte representation back into a
    floating-point number using the specified precision. Supported
    precisions are:

    *   ‘half’   : 16-bit floating-point number (requires NumPy)

    *   ‘single’ : 32-bit floating-point number

    *   ‘double’ : 64-bit floating-point number

    *   ‘quad’   : 128-bit floating-point number (if supported by the
        system)

    :Parameters:
        *   **bytes_like** – The byte data to decode into a
            floating-point number.

        *   **precision** – The precision of the floating-point
            representation. Options are ‘half’, ‘single’, ‘double’,
            ‘quad’.

    :Returns:
        The decoded floating-point number.

    :Raises:
        *   **ValueError** – If an unsupported precision is specified.

        *   **ImportError** – If ‘half’ precision is specified but
            NumPy is not installed.

**aplustools.data.bintools.decode_integer(bytes_like: bytes,
negatives: bool = False, byteorder: Literal['little', 'big'] = 'big')
-> int**

    Decode a bytes object into an integer with optional support for
    negatives and byte order.

    :Parameters:
        *   **bytes_like** – The bytes object to decode.

        *   **negatives** – If True, interprets the integer as signed.
            Defaults to False.

        *   **byteorder** – Byte order to use (‘little’ or ‘big’).
            Defaults to ‘big’.

    :Returns:
        The decoded integer.

    -[ Example ]-

    decode_integer(b’09’)  # 12345 decode_integer(b’ÇÏÿÿ’,
    negatives=True, byteorder=’little’)  # -12345

**aplustools.data.bintools.encode_float(fp: float, precision:
Literal['half', 'single', 'double', 'quad'] = 'single') -> bytes**

    Encode a floating-point number into its byte representation with
    variable precision.

    This function converts a floating-point number into bytes using
    the specified precision. Supported precisions are:

    *   ‘half’   : 16-bit floating-point number (requires NumPy)

    *   ‘single’ : 32-bit floating-point number (standard Python
        float)

    *   ‘double’ : 64-bit floating-point number

    *   ‘quad’   : 128-bit floating-point number (if supported by the
        system)

    :Parameters:
        *   **fp** – The floating-point number to encode.

        *   **precision** – The precision of the floating-point
            representation. Options are ‘half’, ‘single’, ‘double’,
            ‘quad’.

    :Returns:
        The byte representation of the floating-point number.

    :Raises:
        *   **ValueError** – If an unsupported precision is specified.

        *   **ImportError** – If ‘half’ precision is specified but
            NumPy is not installed.

**aplustools.data.bintools.encode_integer(integer: int, negatives:
bool = False, byteorder: Literal['little', 'big'] = 'big') -> bytes**

    Encode an integer into bytes with optional support for negatives
    and byte order.

    :Parameters:
        *   **integer** – The integer to encode.

        *   **negatives** – If True, allows encoding of negative
            integers using two’s complement. Defaults to False.

        *   **byteorder** – Byte order to use (‘little’ or ‘big’).
            Defaults to ‘big’.

    :Returns:
        The byte representation of the integer.

    :Raises:
        **ValueError** – If a negative integer is passed and
        *negatives* is False.

    -[ Example ]-

    encode_integer(12345)  # b’09’ encode_integer(-12345,
    negatives=True, byteorder=’little’)  # b’ÇÏÿÿ’

**aplustools.data.bintools.expected_progressive_length_bytecount(length_of_x:
int) -> int**

    Estimate the number of bytes needed for progressive length
    encoding.

    Given an integer *length_of_x*, this function calculates the
    expected byte count required for a progressive length encoding,
    based on the magnitude of *length_of_x*. This encoding format
    scales the byte length logarithmically with the input size,
    optimizing space usage. Negative values are treated as their
    positive counterparts, and a length of 0 returns 1, the minimum
    amount needed by the encoding.

    :Parameters:
        **length_of_x** – The length value to estimate for encoding.

    :Returns:
        The estimated byte count for encoding *length_of_x*.

**aplustools.data.bintools.expected_varint_length_bytecount(x: int) ->
int**

    Estimate the number of bytes required to encode an integer using
    varint encoding.

    This uses the standard 7-bit chunk scheme, where each byte encodes
    7 bits of actual data, and the 8th bit (MSB) is a continuation
    flag.

    :Parameters:
        **x** – Integer to estimate.

    :Returns:
        Estimated number of bytes required for varint encoding.


    Note:
    -----

    For very large values (x >= ~1.9 sextillion), progressive encoding
    becomes more efficient.

**aplustools.data.bintools.get_progressive_bytes_like(data: bytes) ->
bytes**

    Encode a byte sequence with a progressive-length prefix.

    Uses logarithmic, recursive metadata-based compression. Becomes
    more efficient than varint after ~1.9 sextillion input size.

    :Parameters:
        **data** – The byte sequence to encode.

    :Returns:
        A progressively-encoded byte sequence with prefix.

**aplustools.data.bintools.get_variable_bytes_like(data: bytes) ->
bytes**

    Encode a byte sequence with a length prefix using varint encoding.

    Uses standard varint (7-bit) length encoding, followed by the
    original data. More efficient than progressive for most values
    below ~1.9 sextillion.

    :Parameters:
        **data** – The byte sequence to encode.

    :Returns:
        A varint-prefixed byte sequence.


    Example:
    --------

    >>> get_variable_bytes_like(b'hello')
    b'\x05hello'

**aplustools.data.bintools.nice_bits(bytes_like: bytes | bytearray,
spaced: bool = False, wrap_count: int = 0, to_chars: bool = False,
edge_space: bool = False) -> str**

    Format bits with options for spacing, wrapping, and conversion to
    characters.

    :Parameters:
        *   **bytes_like** (*bytes** | **bytearray*) – Byte sequence
            to format.

        *   **spaced** (*bool**, **optional*) – If True, add spaces
            between bits for readability.

        *   **wrap_count** (*int**, **optional*) – Number of bits per
            line before wrapping.

        *   **to_chars** (*bool**, **optional*) – If True, convert
            bits to characters when possible.

        *   **edge_space** (*bool**, **optional*) – If True, add extra
            space at line edges.

    :Returns:
        Formatted bit string.

    :Return type:
        str

**aplustools.data.bintools.read_progressive_bytes_like(f: BinaryIO) ->
bytes | None**

    Decode a progressively-prefixed byte sequence from a binary
    stream.

    :Parameters:
        **f** – File-like binary stream.

    :Returns:
        The decoded byte sequence.

    :Raises:
        **EOFError** – If stream ends prematurely.

**aplustools.data.bintools.read_progressive_length(f: BinaryIO) ->
int**

    Decode a progressive length-encoded integer from a binary stream.

    This function reads an integer encoded in a progressive-length
    format from a binary input stream. Each segment of the encoding
    specifies the byte length of the next segment, allowing for
    compact and scalable length encoding. The function reads in
    stages, where the least significant bit in each segment indicates
    if more data follows (1 for continue, 0 for stop). The remaining
    bits determine the byte length for the next read.

    :Parameters:
        **f** – A binary file-like object implementing *read* for
        reading the encoded integer.

    :Returns:
        The decoded integer length from the progressive encoding.

    :Raises:
        **EOFError** – If the stream ends before the full integer is
        decoded.

**aplustools.data.bintools.read_variable_bytes_like(f: BinaryIO) ->
bytes | None**

    Decode a varint-prefixed byte sequence from a binary stream.

    Reads the varint-encoded length, then reads that many bytes from
    the stream.

    :Parameters:
        **f** – A binary stream or file-like object.

    :Returns:
        The decoded byte sequence, or None if stream ends.


    Example:
    --------

    >>> import io
    >>> f = io.BytesIO(b'\x05hello')
    >>> read_variable_bytes_like(f)
    b'hello'

**aplustools.data.bintools.read_varint_length(f: BinaryIO) -> int**

    Decode a varint-encoded integer from a binary stream.

    :Parameters:
        **f** – File-like binary stream.

    :Returns:
        Decoded integer.

    :Raises:
        **EOFError** – If stream ends unexpectedly.

**aplustools.data.bintools.set_bits(bytes_like: bytes | bytearray,
start_position: int, bits_: str, byte_order: Literal['big', 'little']
= 'big', return_bytearray: bool = False, auto_expand: bool = False) ->
bytes | bytearray**

    Set specific bits in a byte sequence.

    :Parameters:
        *   **bytes_like** (*bytes** | **bytearray*) – Original bytes
            or bytearray to modify.

        *   **start_position** (*int*) – Start position for the bits.

        *   **bits** (*str*) – A string of bits (‘0’ or ‘1’) to set at
            the start position.

        *   **byte_order** (*Literal**[**"big"**, **"little"**]**,
            **optional*) – Byte order. Defaults to “big”.

        *   **return_bytearray** (*bool**, **optional*) – If True,
            return a bytearray. Otherwise, return bytes.

        *   **auto_expand** (*bool**, **optional*) – If True,
            automatically expand bytearray if necessary.

    :Returns:
        The modified byte sequence.

    :Return type:
        bytes | bytearray

**aplustools.data.bintools.to_progressive_length(length_of_x: int,
margin_of_error: float = 2) -> bytes**

    Encode an integer into a recursive progressive-length byte format.

    This encoding represents the length using a self-describing,
    logarithmic byte structure. It is slightly less efficient than
    varint encoding for small numbers, but becomes more compact for
    extremely large values x ≈ 1,919,742,501,929,869,639,680 (above
    ~1.9 sextillion). But then it stays very close to the optimal
    encoding size:

        1.03125 when 1 is the byte length of length_of_x, varint sits
        at a 1.125

    The encoding grows recursively based on the magnitude of the
    number, using a structure where each level encodes metadata about
    the next, resulting in space savings at high scales.

    :Parameters:
        *   **length_of_x** – The non-negative integer to encode.

        *   **margin_of_error** – Internal tuning parameter for buffer
            sizing (optional).

    :Returns:
        A byte-encoded representation of the input length.

    :Raises:
        **ValueError** – If *length_of_x* is negative.

**aplustools.data.bintools.to_varint_length(x: int) -> bytes**

    Encode an integer using standard varint encoding (7 bits per byte,
    MSB continuation flag).

    :Parameters:
        **x** – Non-negative integer.

    :Returns:
        Varint-encoded byte sequence.


    Note:
    -----

    For large integers (x > ~1.9 sextillion), progressive encoding may
    be more efficient.


aplustools.data.dummy module
============================

TBA

**class aplustools.data.dummy.Dummy2(*args: Any, **kwargs: Any)**

    Bases: `DummyBase <#aplustools.data.dummy.DummyBase>`_

    A dummy class designed for Python 2 compatibility, raising an
    error if used in Python 3.

    **__init__(*args: Any, **kwargs: Any) -> None**

        Initialize the Dummy2 class and raise an error if not used in
        Python 2.

    **next() -> None**

        Raise StopIteration for the next method (Python 2
        compatibility).

**class aplustools.data.dummy.Dummy3(*args: Any, **kwargs: Any)**

    Bases: `DummyBase <#aplustools.data.dummy.DummyBase>`_

    A dummy class designed for Python 3 compatibility, raising an
    error if used in Python 2.

    **__init__(*args: Any, **kwargs: Any) -> None**

        Initialize the Dummy3 class and raise an error if not used in
        Python 3.

**class aplustools.data.dummy.DummyBase(*args: Any, **kwargs: Any)**

    Bases: ``object``

    A dummy base class that overrides many dunder methods with basic
    implementations that return default values or ‘self’. This can be
    used as a placeholder or mock object in contexts where these
    methods need to be called without meaningful behavior.

    **__init__(*args: Any, **kwargs: Any) -> None**

        Initialize the DummyBase object with any arguments.


aplustools.data.storage module
==============================

TBA

**class aplustools.data.storage.BinaryStorage(filepath: str,
max_cache_size: int = 128)**

    Bases: `StorageMedium <#aplustools.data.storage.StorageMedium>`_

    A storage medium using binary format to store and retrieve
    key-data pairs.

**class aplustools.data.storage.JSONStorage(filepath: str,
max_cache_size: int = 128, beautify: bool = False)**

    Bases: `StorageMedium <#aplustools.data.storage.StorageMedium>`_

    A storage medium using JSON files to store and retrieve key-data
    pairs.

    **__init__(filepath: str, max_cache_size: int = 128, beautify:
    bool = False) -> None**

        Initializes the StorageMedium with an LRU cache and a lock for
        thread safety.

        :Parameters:
            **max_cache_size** (*int**, **optional*) – The maximum
            size of the LRU cache. Defaults to 100.

**class aplustools.data.storage.SQLite3Storage(filepath: str, tables:
tuple[str, ...] = ('storage',), drop_unused_tables: bool = False,
use_wal_journal_mode: bool = False)**

    Bases: `StorageMedium <#aplustools.data.storage.StorageMedium>`_

    A storage medium using an SQLite3 database to store and retrieve
    key-data pairs.

    **__init__(filepath: str, tables: tuple[str, ...] = ('storage',),
    drop_unused_tables: bool = False, use_wal_journal_mode: bool =
    False) -> None**

        Initializes the SQLite3Storage with a database file.

        :Parameters:
            **filepath** – The path to the SQLite3 database file.

    **create_storage(at: str) -> int**

        Initializes the database with a table for key-value storage.

    **make_sure_exists(table: str, at: str) -> None**

        Ensures a specified table exists in an SQLite database.

        Connects to the SQLite database at the given path and checks
        if the specified table exists. If not, it creates the table
        with *key* and *value* columns for storing key-value pairs.

        :Parameters:
            *   **table** (*str*) – The name of the table to check or
                create.

            *   **at** (*str*) – The path to the SQLite database file.

        :Returns:
            None

    **retrieve(keys: list[str]) -> list[str | None]**

        Retrieve the data stored under the specified key.

        :Parameters:
            **keys** – The keys associated with the data.

        :Returns:
            The retrieved data or None if the key doesn’t exist.

    **store(items: dict[str, str]) -> None**

        Store the data under a specified key.

        :Parameters:
            **items** – A dictionary with items to be stored.

    **switch_table(table: str) -> None**

        Switch to a different table within the same database.

        :Parameters:
            **table** – The name of the new table to use.

**class aplustools.data.storage.SimpleBinaryStorage(filepath: str)**

    Bases: `SimpleStorageMedium
    <#aplustools.data.storage.SimpleStorageMedium>`_

    A storage medium using binary format to store and retrieve
    key-data pairs.

    **create_storage(at: str) -> None**

        Create an empty binary file if it doesn’t exist.

**class aplustools.data.storage.SimpleJSONStorage(filepath: str,
beautify: bool = False)**

    Bases: `SimpleStorageMedium
    <#aplustools.data.storage.SimpleStorageMedium>`_

    A simple storage medium using JSON files to store and retrieve
    key-data pairs.

    **__init__(filepath: str, beautify: bool = False) -> None**

        Initializes the StorageMedium with the specified file path.

        :Parameters:
            **filepath** (*str*) – The path to the storage file.

    **create_storage(at: str) -> None**

        Create an empty JSON file if it doesn’t exist.

**class aplustools.data.storage.SimpleSQLite3Storage(filepath: str,
tables: tuple[str, ...] = ('storage',), drop_unused_tables: bool =
False)**

    Bases: `SimpleStorageMedium
    <#aplustools.data.storage.SimpleStorageMedium>`_

    A storage medium using an SQLite3 database to store and retrieve
    key-data pairs. This is not thread-safe.

    **__init__(filepath: str, tables: tuple[str, ...] = ('storage',),
    drop_unused_tables: bool = False) -> None**

        Initializes the SQLite3Storage with a database file.

        :Parameters:
            **filepath** – The path to the SQLite3 database file.

    **create_storage(at: str) -> None**

        Initialize the SQLite database with a table for key-value
        storage.

    **static make_sure_exists(table: str, at: str) -> None**

        Ensures a specified table exists in an SQLite database.

        Connects to the SQLite database at the given path and checks
        if the specified table exists. If not, it creates the table
        with *key* and *value* columns for storing key-value pairs.

        :Parameters:
            *   **table** (*str*) – The name of the table to check or
                create.

            *   **at** (*str*) – The path to the SQLite database file.

        :Returns:
            None

    **retrieve(keys: list[str]) -> list[str | None]**

        Retrieve the data stored under the specified key.

        :Parameters:
            **keys** – The keys associated with the data.

        :Returns:
            The retrieved data or None if the key doesn’t exist.

    **store(items: dict[str, str]) -> None**

        Store the data under a specified key.

        :Parameters:
            **items** – A dictionary with items to be stored.

    **switch_table(table: str) -> None**

        Switch to a different table within the same database.

        :Parameters:
            **table** – The name of the new table to use.

**class aplustools.data.storage.SimpleStorageMedium(filepath: str)**

    Bases: ``object``

    A base class to define the interface for different storage
    mediums. Subclasses should implement methods to store and retrieve
    data efficiently. SimpleStorageMedium doesn’t define any standard
    for multi user access.

    **_store_data(f, items**

        dict[str, str]) -> None: Store the data into the storage
        medium.

    **_retrieve_data(f, keys**

        list[str]) -> list[str | None]: Retrieve data from the storage
        medium.

    **__init__(filepath: str) -> None**

        Initializes the StorageMedium with the specified file path.

        :Parameters:
            **filepath** (*str*) – The path to the storage file.

    **create_storage(at: str) -> None**

        Creates storage at the specified file location if it doesn’t
        exist.

    **filepath() -> str**

        Returns the filepath of the StorageMedium object.

    **retrieve(keys: list[str]) -> list[str | None]**

        Retrieve the data stored under the specified keys.

        :Parameters:
            **keys** (*list**[**str**]*) – The keys associated with
            the data.

        :Returns:
            The retrieved data or None if the key doesn’t exist.

        :Return type:
            list[str | None]

    **store(items: dict[str, str]) -> None**

        Store the data under a specified key.

        :Parameters:
            **items** (*dict**[**str**, **str**]*) – A dictionary with
            items to be stored.

**class aplustools.data.storage.StorageMedium(filepath: str,
max_cache_size: int = 128)**

    Bases: ``object``

    A base class to define the interface for different storage
    mediums. Subclasses should implement methods to store and retrieve
    data efficiently. Implements multiuser compatibility by using a
    versioning counter with LRU caching.

    ``_read_cache``

        An instance of an LRU cache to store recently accessed data.

        :Type:
            LRUCache

    ``_lock``

        A lock to handle concurrency for versioning in a multiuser
        setup.

        :Type:
            _Lock

    **_increment_version(file**

        str) -> int: Increments the version counter stored in the
        specified file, cycling from 255 back to 0.

    **_get_version(file**

        str) -> int: Retrieves the current version counter from the
        specified file.

    **__init__(filepath: str, max_cache_size: int = 128) -> None**

        Initializes the StorageMedium with an LRU cache and a lock for
        thread safety.

        :Parameters:
            **max_cache_size** (*int**, **optional*) – The maximum
            size of the LRU cache. Defaults to 100.

    **acquire(timeout: float = -1) -> None**

        Sets the lock for multiple operations.

        :Parameters:
            **timeout** – Timeout before returning if lock cannot get
            acquired.

    **create_storage(at: str) -> int**

        Creates a storage at the specified file location. If the file
        already exists it returns the storages version. :param at: The
        storage filepath. :return: The version of the storage.

    **filepath() -> str**

        Returns the filepath of the StorageMedium object.

    **classmethod from_webresource(new_file_path: str, webresource:
    str, max_cache_size: int = 128) -> Self**

        Create an instance of the class by downloading a web resource.

        :Parameters:
            *   **new_file_path** (*str*) – The path where the
                downloaded web resource will be saved.

            *   **webresource** (*str*) – The URL of the web resource
                to download.

            *   **max_cache_size** (*int**, **optional*) – The maximum
                cache size for the instance. Defaults to 128.

        :Returns:
            An instance of the class initialized with the downloaded
            resource.

        :Return type:
            MyClass

        :Raises:
            *   **requests.exceptions.RequestException** – If the
                download fails.

            *   **IOError** – If the file cannot be written to the
                specified path.

    **release() -> None**

        Releases the lock acquired with acquire(timeout=…) :return:

    **retrieve(keys: list[str]) -> list[str | None]**

        Retrieve the data stored under the specified key from the
        file.

        :Parameters:
            **keys** – The keys associated with the data.

        :Returns:
            The retrieved data or None if the key doesn’t exist.

    **store(items: dict[str, str]) -> None**

        Store the data under a specified key.

        :Parameters:
            **items** – A dictionary with items to be stored.


Module contents
===============

TBA

**class aplustools.data.SingletonMeta**

    Bases: ``type``

    Metaclass to make UnifiedRequestHandlerAdvanced a Singleton.

**class aplustools.data.Sorters**

    Bases: ``Generic``[``_T``]

    A utility class that implements various sorting algorithms for
    lists of comparable elements.

    The class provides static and class methods for commonly used
    sorting techniques, including selection sort, insertion sort,
    bubble sort, switch sort, quicksort, and merge sort. Each method
    returns a new sorted list without modifying the original list.

    Sorting Algorithms:
        *   selection_sort: Sorts using selection sort.

        *   insertion_sort: Sorts using insertion sort.

        *   switch_sort: Sorts by swapping any unordered elements
            (similar to bubble sort).

        *   bubble_sort: Sorts using bubble sort.

        *   quick_sort: Sorts using the quicksort algorithm.

        *   merge_sort: Sorts using the merge sort algorithm.

    Quicksort and merge sort utilize recursive helper methods
    (_quick_helper and _merge) and partition/merge functions to
    efficiently sort the list.

    All sorting methods operate on a copy of the input list, ensuring
    that the original list remains unchanged.

    This class works with any elements that support comparison
    operations (e.g., <, >, <=, >=).

    **static bubble_sort(iterable: list[_T]) -> list[_T]**

        Performs bubble sort on a list of comparable elements.

        :Parameters:
            **iterable** (*list**[**T**]*) – The list to be sorted.

        :Returns:
            A new list with the elements sorted in ascending order.

        :Return type:
            list[T]

    **static insertion_sort(iterable: list[_T]) -> list[_T]**

        Performs insertion sort on a list of comparable elements.

        :Parameters:
            **iterable** (*list**[**T**]*) – The list to be sorted.

        :Returns:
            A new list with the elements sorted in ascending order.

        :Return type:
            list[T]

    **classmethod merge_sort(iterable: list[_T]) -> list[_T]**

        Performs merge sort on a list of comparable elements.

        :Parameters:
            **iterable** (*list**[**T**]*) – The list to be sorted.

        :Returns:
            A new list with the elements sorted in ascending order.

        :Return type:
            list[T]

    **classmethod quick_sort(iterable: list[_T]) -> list[_T]**

        Performs quicksort on a list of comparable elements.

        :Parameters:
            **iterable** (*list**[**T**]*) – The list to be sorted.

        :Returns:
            A new list with the elements sorted in ascending order.

        :Return type:
            list[T]

    **static selection_sort(iterable: list[_T]) -> list[_T]**

        Performs selection sort on a list of comparable elements.

        :Parameters:
            **iterable** (*list**[**T**]*) – The list to be sorted.

        :Returns:
            A new list with the elements sorted in ascending order.

        :Return type:
            list[T]

    **static switch_sort(iterable: list[_T]) -> list[_T]**

        Performs a basic sort by comparing and swapping elements
        (similar to bubble sort).

        :Parameters:
            **iterable** (*list**[**T**]*) – The list to be sorted.

        :Returns:
            A new list with the elements sorted in ascending order.

        :Return type:
            list[T]

**class aplustools.data.StdList(default_factory=None, *args)**

    Bases: ``list``

    A list with extended behavior for setting defaults and flexible
    indexing.

    Supports: - Default value generation for out-of-bounds indices. -
    Tuple indexing for retrieving multiple elements. - Custom default
    values for non-existent indices.

    **__init__(default_factory=None, *args) -> None**

    **get(key: int, default_factory=None) -> Any**

**aplustools.data.align_to_next(value: int, alignment: int) -> int**

    Align a value to the next multiple of the given alignment.

    This function rounds the input *value* up to the nearest multiple
    of *alignment*. Zero counts as a multiple.

    Parameters: value : int

        The value to be aligned.

    alignment : int
        The alignment boundary to which the value should be aligned.

    Returns: int

        The next multiple of *alignment* that is greater than or equal
        to *value*.

    Example: >>> align_to_next(37, 8) 40 >>> align_to_next(0, 8) 0 >>>
    align_to_next(0, 8) or 8 # If you don’t want 0 as a result 8

**aplustools.data.align_to_previous(value: int, alignment: int) ->
int**

    Align a value to the previous multiple of the given alignment.

    This function rounds the input *value* down to the nearest
    multiple of *alignment*. Zero counts as a multiple.

    Parameters: value : int

        The value to be aligned.

    alignment : int
        The alignment boundary to which the value should be aligned.

    Returns: int

        The largest multiple of *alignment* that is less than or equal
        to *value*.

    Example: >>> align_to_previous(37, 8) 32 >>> align_to_previous(4,
    8) 0 >>> align_to_previous(4, 8) or 8 # If you don’t want 0 as a
    result 8

**aplustools.data.beautify_json(data_dict: dict[str, Any]) -> str**

    Beautifies a dictionary by converting it to a pretty-printed JSON
    string.

    :Parameters:
        **data_dict** (*dict*) – The dictionary to be beautified.

    :Returns:
        The beautified JSON string.

    :Return type:
        str

**aplustools.data.cutoff_iterable(iterable: list | tuple | dict | set,
start: int = 0, max_elements_right: int = 3, max_elements_left: int =
0, show_hidden_elements_num: bool = False, return_lst: bool = False)
-> str | list**

    Truncate and format an iterable with optional placeholders for
    hidden elements.

    :Parameters:
        *   **iterable** (*list** | **tuple** | **dict** | **set*) –
            The iterable to format.

        *   **start** (*int*) – Starting index for visible elements.

        *   **max_elements_right** (*int*) – Max elements to show to
            the right.

        *   **max_elements_left** (*int*) – Max elements to show to
            the left.

        *   **show_hidden_elements_num** (*bool*) – Show count of
            hidden elements.

        *   **return_lst** (*bool*) – If True, return as a list.
            Otherwise, return a formatted string.

    :Returns:
        Formatted string or list with truncated elements.

    :Return type:
        str | list

**aplustools.data.cutoff_string(string: str, max_chars_start: int = 4,
max_chars_end: int = 0, show_hidden_chars_num: bool = False) -> str**

    Truncate a string with optional placeholders for hidden
    characters.

    :Parameters:
        *   **string** (*str*) – The string to truncate.

        *   **max_chars_start** (*int*) – Max characters to show at
            the start.

        *   **max_chars_end** (*int*) – Max characters to show at the
            end.

        *   **show_hidden_chars_num** (*bool*) – Show count of hidden
            characters.

    :Returns:
        Formatted truncated string.

    :Return type:
        str

**aplustools.data.format_type(tp: Any, show_origin: bool = False) ->
str**

    Recursively formats any type into a string

**aplustools.data.gen_map(functions: Iterable[Callable[[...], Any]],
args_iter: Iterable[tuple[Any, ...]], kwargs_iter: Iterable[dict[str,
Any]]) -> Iterator[Any]**

    Applies each function in the given iterable *functions* to
    corresponding arguments and keyword arguments from *args_iter* and
    *kwargs_iter*, yielding the results one by one.

    :Parameters:
        *   **functions** (*Iterable**[**Callable**[**...**,
            **Any**]**]*) – An iterable of callable objects
            (functions) to be applied.

        *   **args_iter** (*Iterator**[**Any**]*) – An iterator of
            positional argument tuples for each function.

        *   **kwargs_iter** (*Iterator**[**Dict**[**str**,
            **Any**]**]*) – An iterator of keyword argument
            dictionaries for each function.

    :Yields:
        *Iterator[Any]* – A generator yielding the results of applying
        each function to its corresponding arguments and keyword
        arguments.

**aplustools.data.isEvenFloat(x: float | str) -> tuple[bool, bool]**

    Check if a floating-point number has an even integer and
    fractional part.

    :Parameters:
        **x** (*float** | **str*) – The floating-point number or its
        string representation.

    :Returns:
        Tuple containing two booleans; the first indicates if the
        integer
            part is even, the second indicates if the fractional part
            is even.

    :Return type:
        tuple[bool, bool]

**aplustools.data.isEvenInt(x: int) -> int**

    Determine if an integer is even.

    :Parameters:
        **x** (*int*) – The integer to check.

    :Returns:
        1 if the integer is even, otherwise 0.

    :Return type:
        int

**aplustools.data.isOddFloat(x: float | str) -> tuple[bool, bool]**

    Check if a floating-point number has an odd integer and fractional
    part.

    :Parameters:
        **x** (*float** | **str*) – The floating-point number or its
        string representation.

    :Returns:
        Tuple containing two booleans; the first indicates if the
        integer
            part is odd, the second indicates if the fractional part
            is odd.

    :Return type:
        tuple[bool, bool]

**aplustools.data.isOddInt(x: int) -> int**

    Determine if an integer is odd.

    :Parameters:
        **x** (*int*) – The integer to check.

    :Returns:
        1 if the integer is odd, otherwise 0.

    :Return type:
        int

**aplustools.data.minmax(to_reduce, min_val, max_val) -> Any**

    Clamp a value within a specified minimum and maximum range.

    :Parameters:
        *   **to_reduce** (*SupportsRichComparisonsT*) – The value to
            clamp.

        *   **min_val** (*SupportsRichComparisonsT*) – The minimum
            allowable value.

        *   **max_val** (*SupportsRichComparisonsT*) – The maximum
            allowable value.

    :Returns:
        The clamped value, ensuring it falls within [min_val,
        max_val].

    :Return type:
        SupportsRichComparisonsT

**aplustools.data.reverse_map(functions: Iterable[Callable[[...],
Any]], *args: Any, **kwargs: Any) -> list[Any]**

    Applies each function in the given iterable *functions* to the
    provided arguments and keyword arguments.

    :Parameters:
        *   **functions** (*Iterable**[**Callable**[**...**,
            **Any**]**]*) – An iterable of callable objects
            (functions) to be applied.

        *   ***args** (*Any*) – Positional arguments passed to each
            function.

        *   ****kwargs** (*Any*) – Keyword arguments passed to each
            function.

    :Returns:
        A list of results, where each element is the result of
        applying a function from *functions* to the provided arguments
        and keyword arguments.

    :Return type:
        list[Any]

**aplustools.data.unnest_iterable(iterable: Iterable, max_depth: int =
4) -> list[Any]**

    Flatten a nested iterable structure up to a specified depth.

    :Parameters:
        *   **iterable** (*Any*) – The nested structure to flatten.

        *   **max_depth** (*int*) – Maximum depth to flatten.

    :Returns:
        A flattened list of elements up to *max_depth*.

    :Return type:
        list

**aplustools.data.what_class(cls: Type[Any], spaced_methods: bool =
False, type_names: bool = True, show_type_origin: bool = False,
show_method_origin: bool = False, show_cls_origin: bool = False,
print_def: bool = True) -> str**

    Analyzes the passed class, formats it into a string, and
    optionally prints it.

    :Parameters:
        *   **cls**

        *   **spaced_methods**

        *   **type_names**

        *   **show_type_origin**

        *   **show_method_origin**

        *   **show_cls_origin**

        *   **print_def**

    :Returns:
**aplustools.data.what_func(func: Callable, type_names: bool = True,
show_type_origin: bool = False, show_method_origin: bool = False,
print_def: bool = True) -> str**

    Analyzes the passed function, formats it into a nice string and
    optionally prints it.

    :Parameters:
        *   **func**

        *   **type_names**

        *   **show_type_origin**

        *   **show_method_origin**

        *   **print_def**

    :Returns:
**aplustools.data.what_module(module: ModuleType, spaced: bool = True,
spaced_methods: bool = False, type_names: bool = True,
show_type_origin: bool = False, show_method_origin: bool = False,
show_cls_origin: bool = False, print_def: bool = True) -> str**

    Analyzes the passed module, formats it into a string, and
    optionally prints it.

    :Parameters:
        *   **module**

        *   **spaced**

        *   **spaced_methods**

        *   **type_names**

        *   **show_type_origin**

        *   **show_method_origin**

        *   **show_cls_origin**

        *   **print_def**

    :Returns: