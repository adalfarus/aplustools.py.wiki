
aplustools.io package
*********************


Submodules
==========


aplustools.io.concurrency module
================================

TBA

**class
aplustools.io.concurrency.HyperScalingDynamicThreadPoolExecutor(min_workers:
int = 0, max_workers: int | None = None, check_interval: float = 1.0,
thread_name_prefix: str = '', initializer: Callable[[object | None],
None] = None, initargs: tuple[Any, ...] = ())**

    Bases: ``ThreadPoolExecutor``

    A highly dynamic thread pool executor that rapidly scales the
    number of worker threads based on workload demand.

    This executor adjusts the number of threads between a minimum and
    maximum range, with a focus on rapid scaling up and down. Idle
    threads are aggressively cleaned up at regular intervals to ensure
    optimal resource management. The pool dynamically and quickly
    scales the number of active threads according to the task load.

    ``_min_workers``

        The minimum number of worker threads that should always remain
        active.

        :Type:
            int

    ``_max_workers``

        The maximum number of worker threads allowed in the pool. If
        None, the number of workers can grow indefinitely based on the
        workload.

        :Type:
            int | None

    ``_check_interval``

        The interval (in seconds) between checks for idle threads to
        join or remove. Lower values lead to more frequent checks and
        faster thread scaling.

        :Type:
            float

    ``_thread_name_prefix``

        Optional prefix to name the worker threads, useful for
        identifying threads in logs or debugging.

        :Type:
            str

    ``_initializer``

        A callable that initializes each worker thread when it is
        created, useful for setting up thread-specific state (e.g.,
        opening a database connection).

        :Type:
            Callable

    ``_initargs``

        A tuple of arguments to pass to the *initializer* callable for
        initializing worker threads.

        :Type:
            tuple

    -[ Example ]-

    executor = HyperDynamicThreadPoolExecutor(min_workers=2,
    max_workers=100, check_interval=0.1)
    executor.submit(task_function)

    **_join_threads()**

        Private method that checks the pool for idle threads and
        aggressively joins (terminates) them to release resources.

    **shutdown(wait=True, cancel_futures=False)**

        Gracefully shuts down the thread pool by joining all threads
        and optionally canceling pending futures.

    -[ Notes ]-

    *   This class is designed for environments where the workload
        fluctuates rapidly, and thread management needs to respond
        quickly to avoid over or under-utilization of resources.

    *   It uses a timer to aggressively check and join idle threads at
        the defined *check_interval*, allowing for faster scaling
        compared to other thread pool implementations.

    *   The *_lock* attribute ensures that thread pool modifications
        (such as joining threads or resizing the pool) are
        thread-safe.

    **__init__(min_workers: int = 0, max_workers: int | None = None,
    check_interval: float = 1.0, thread_name_prefix: str = '',
    initializer: Callable[[object | None], None] = None, initargs:
    tuple[Any, ...] = ()) -> None**

        Initializes a new ThreadPoolExecutor instance.

        :Parameters:
            *   **max_workers** – The maximum number of threads that
                can be used to execute the given calls.

            *   **thread_name_prefix** – An optional name prefix to
                give our threads.

            *   **initializer** – A callable used to initialize worker
                threads.

            *   **initargs** – A tuple of arguments to pass to the
                initializer.

    **shutdown(wait: bool = True, *, cancel_futures: bool = False) ->
    None**

        Clean-up the resources associated with the Executor.  It is
        safe to call this method several times. Otherwise, no other
        methods can be called after this one.  Args: wait: If True
        then shutdown will not return until all running futures have
        finished executing and the resources used by the executor have
        been reclaimed. cancel_futures: If True then shutdown will
        cancel all pending futures. Futures that are completed or
        running will not be cancelled.

        :Parameters:
            *   **wait** – If True then shutdown will not return until
                all running futures have finished executing and the
                resources used by the executor have been reclaimed.

            *   **cancel_futures** – If True then shutdown will cancel
                all pending futures. Futures that are completed or
                running will not be cancelled.

        :Returns:
**class
aplustools.io.concurrency.LazyDynamicThreadPoolExecutor(min_workers:
int = 0, max_workers: int | None = None, check_interval: float = 1.0,
max_join_number: int = 5, thread_name_prefix: str = '', initializer:
Callable[[object | None], None] = None, initargs: tuple[Any, ...] =
())**

    Bases: `HyperScalingDynamicThreadPoolExecutor
    <#aplustools.io.concurrency.HyperScalingDynamicThreadPoolExecutor>`_

    A thread pool executor that dynamically manages a pool of worker
    threads, with a lazy scaling mechanism.

    This executor adjusts the number of threads between a minimum and
    maximum range, scaling the pool size based on the workload and
    checking for idle threads at regular intervals. Idle threads are
    joined and cleaned up when necessary. The thread pool lazily
    adjusts its size, meaning it only scales up or down as required by
    the task load.

    Configurations known to work well are (min_workers, max_workers,
    max_join_number, check_interval): - (5, 100-200, 10, 2.0) - (5,
    100-200, 5, 1.0) - (2, 10, 5, 5.0)

    ``_min_workers``

        The minimum number of worker threads that should always remain
        active.

        :Type:
            int

    ``_max_workers``

        The maximum number of worker threads allowed in the pool. If
        None, the number of workers can grow indefinitely based on the
        workload.

        :Type:
            int | None

    ``_check_interval``

        The interval (in seconds) between checks for idle threads to
        join.

        :Type:
            float

    ``_max_join_number``

        The maximum number of threads to be joined in one pass during
        the idle check.

        :Type:
            int

    ``_thread_name_prefix``

        Optional prefix to name the worker threads. Helps in
        identifying threads in logs.

        :Type:
            str

    ``_initializer``

        A callable that initializes each worker thread when it is
        created. This is useful for setting up thread-specific state
        (e.g., opening a database connection).

        :Type:
            Callable

    ``_initargs``

        A tuple of arguments to pass to the *initializer* callable for
        initializing worker threads.

        :Type:
            tuple

    -[ Example ]-

    executor = LazyDynamicThreadPoolExecutor(min_workers=2,
    max_workers=10, check_interval=1.0) executor.submit(task_function)

    **_join_threads()**

        Private method that checks the pool for idle threads and joins
        them to release resources.

    **shutdown(wait=True, cancel_futures=False)**

        Gracefully shuts down the thread pool by joining all threads
        and optionally canceling pending futures.

    -[ Notes ]-

    *   This class uses a timer to periodically check for idle threads
        and manages resources efficiently by dynamically adjusting the
        thread pool size based on the workload.

    *   The *_lock* attribute ensures that thread pool modifications
        (such as joining threads or resizing the pool) are
        thread-safe.

    **__init__(min_workers: int = 0, max_workers: int | None = None,
    check_interval: float = 1.0, max_join_number: int = 5,
    thread_name_prefix: str = '', initializer: Callable[[object |
    None], None] = None, initargs: tuple[Any, ...] = ()) -> None**

        Initializes a new ThreadPoolExecutor instance.

        :Parameters:
            *   **max_workers** – The maximum number of threads that
                can be used to execute the given calls.

            *   **thread_name_prefix** – An optional name prefix to
                give our threads.

            *   **initializer** – A callable used to initialize worker
                threads.

            *   **initargs** – A tuple of arguments to pass to the
                initializer.

**class
aplustools.io.concurrency.LazySelfManagingDynamicThreadPoolExecutor(min_workers:
int = 0, max_workers: int | None = None, check_interval: float = 1.0,
max_join_number: int = 5, thread_name_prefix: str = '', initializer:
Callable[[object | None], None] = None, initargs: tuple[Any, ...] =
())**

    Bases: `LazyDynamicThreadPoolExecutor
    <#aplustools.io.concurrency.LazyDynamicThreadPoolExecutor>`_

    A self-managing dynamic thread pool executor that lazily scales
    worker threads based on workload demands.

    This thread pool dynamically adjusts the number of active worker
    threads between a specified minimum and maximum. Each worker
    thread autonomously monitors its own workload and decides whether
    to terminate if no tasks are available, leading to efficient
    resource management. The pool lazily scales up or down as tasks
    are added or completed.

    ``_min_workers``

        The minimum number of worker threads that should always remain
        active.

        :Type:
            int

    ``_max_workers``

        The maximum number of worker threads allowed in the pool. If
        None, the number of workers can grow indefinitely based on the
        workload.

        :Type:
            int | None

    ``_check_interval``

        The interval (in seconds) between idle thread checks.

        :Type:
            float

    ``_max_join_number``

        The maximum number of idle threads that can be joined in one
        pass during the idle check.

        :Type:
            int

    ``_thread_name_prefix``

        Optional prefix to name the worker threads for easier
        identification in logs.

        :Type:
            str

    ``_initializer``

        A callable to initialize each worker thread when it is
        created, useful for setting up thread-specific resources
        (e.g., opening database connections).

        :Type:
            Callable

    ``_initargs``

        A tuple of arguments to pass to the *initializer* callable.

        :Type:
            tuple

    -[ Example ]-

    executor =
    LazySelfManagingDynamicThreadPoolExecutor(min_workers=2,
    max_workers=10, check_interval=1.0) executor.submit(task_function)

    **_lazy_self_reporting_worker()**

        Private worker method where each thread monitors its workload,
        reports idle state, and determines whether to shut down when
        there are no tasks.

    **_join_threads()**

        Private method that checks for idle threads and joins them to
        release resources.

    **shutdown(wait=True, cancel_futures=False)**

        Gracefully shuts down the thread pool by joining all threads
        and optionally canceling pending futures.

    -[ Notes ]-

    *   Each worker thread autonomously reports its state and handles
        its lifecycle (lazy termination) when idle, contributing to
        efficient resource usage.

    *   The class periodically checks for idle threads and manages
        resources by dynamically resizing the pool as needed.

    *   Thread pool modifications (e.g., joining threads or resizing)
        are thread-safe due to the use of a *_lock* attribute.

    **__init__(min_workers: int = 0, max_workers: int | None = None,
    check_interval: float = 1.0, max_join_number: int = 5,
    thread_name_prefix: str = '', initializer: Callable[[object |
    None], None] = None, initargs: tuple[Any, ...] = ()) -> None**

        Initializes a new ThreadPoolExecutor instance.

        :Parameters:
            *   **max_workers** – The maximum number of threads that
                can be used to execute the given calls.

            *   **thread_name_prefix** – An optional name prefix to
                give our threads.

            *   **initializer** – A callable used to initialize worker
                threads.

            *   **initargs** – A tuple of arguments to pass to the
                initializer.

**class aplustools.io.concurrency.SharedLDTPE**

    Bases: `LazyDynamicThreadPoolExecutor
    <#aplustools.io.concurrency.LazyDynamicThreadPoolExecutor>`_

    **__init__() -> None**

        Initializes a new ThreadPoolExecutor instance.

        :Parameters:
            *   **max_workers** – The maximum number of threads that
                can be used to execute the given calls.

            *   **thread_name_prefix** – An optional name prefix to
                give our threads.

            *   **initializer** – A callable used to initialize worker
                threads.

            *   **initargs** – A tuple of arguments to pass to the
                initializer.

    **create_handle() -> int**

    **reserve(amount_of_threads: int, handle: int) -> None**

    **submit(task, handle: int) -> None**

        Submits a callable to be executed with the given arguments.

        Schedules the callable to be executed as fn(*args, **kwargs)
        and returns a Future instance representing the execution of
        the callable.

        :Returns:
            A Future representing the given call.

**class aplustools.io.concurrency.SharedStruct(struct_format: str,
create: bool = False, shm_name: str | None = None, *_,
overwrite_mp_lock: RLock | None = None)**

    Bases: ``object``

    Shared memory through processes

    ``REFERENCE``

        alias of ``_SharedReference``

    **__init__(struct_format: str, create: bool = False, shm_name: str
    | None = None, *_, overwrite_mp_lock: RLock | None = None) ->
    None**

    **close() -> None**

        Close the shared memory segment.

    **classmethod from_reference(ref: _SharedReference) -> Self**

        Loads a shared struct obj from a shared reference

    **get_data() -> tuple[Any, ...]**

        Get data from the shared memory structure. :return: Tuple of
        values unpacked from the shared memory.

    **get_field(index: int) -> Any**

        Get a single field from the shared memory structure. :param
        index: Index of the field to get (starting from 0). :return:
        The value of the field, unpacked based on the struct format.

    **reference() -> _SharedReference**

        References this shared struct in a simpler data structure

    **set_data(*values) -> None**

        Set data in the shared memory structure. :param values: Values
        to set, matching the struct format.

    **set_field(index: int, value: Any) -> None**

        Set a single field in the shared memory structure. :param
        index: Index of the field to set (starting from 0). :param
        value: The value to set, matching the struct format at the
        specified index.

    **set_lock() -> None**

        Sets the lock for multiple operations.

    **unlink() -> None**

        Unlock the shared memory segment (only call this if you own
        the memory).

    **unset_lock() -> None**

        Unsets the lock.

**class aplustools.io.concurrency.ThreadSafeList(*args: Any, **kwargs:
Any)**

    Bases: ``list``[``_T``], ``Generic``[``_T``]

    A thread-safe implementation of a Python list, ensuring that all
    mutation operations are protected by a lock.

    This class extends the built-in Python *list* and overrides key
    methods to ensure that operations like appending, removing,
    setting items, and modifying the list are thread-safe. It uses a
    lock (*_TLock*) to synchronize access, making it safe for use in
    multithreaded environments.

    This class is useful when you need a list that can be shared
    between threads and you want to prevent race conditions when
    modifying the list. Read operations such as *__getitem__* and
    *__len__* are also protected for full thread safety, though
    read-only operations are generally safe unless done concurrently
    with writes.

    **__init__(*args: Any, **kwargs: Any) -> None**

    **append(item: _T) -> None**

        Append object to the end of the list.

    **clear() -> None**

        Remove all items from list.

    **copy() -> list[_T]**

        Return a shallow copy of the list.

    **count(item: _T) -> int**

        Return number of occurrences of value.

    **extend(iterable: Iterable[_T]) -> None**

        Extend list by appending elements from the iterable.

    **index(item: _T, *args) -> int**

        Return first index of value.

        Raises ValueError if the value is not present.

    **insert(index: int, item: _T) -> None**

        Insert object before index.

    **pop(index: int = -1) -> _T**

        Remove and return item at index (default last).

        Raises IndexError if list is empty or index is out of range.

    **remove(item: _T) -> None**

        Remove first occurrence of value.

        Raises ValueError if the value is not present.

    **reverse() -> None**

        Reverse *IN PLACE*.

    **sort(*, key=None, reverse: bool = False) -> None**

        Sort the list in ascending order and return None.

        The sort is in-place (i.e. the list itself is modified) and
        stable (i.e. the order of two equal elements is maintained).

        If a key function is given, apply it once to each list item
        and sort them, ascending or descending, according to their
        function values.

        The reverse flag can be set to sort in descending order.


aplustools.io.env module
========================

TBA

``aplustools.io.env.BaseSystemType``

    alias of ``_BaseSystem``

**class aplustools.io.env.BasicSystemFunctions**

    Bases: ``object``

    Encapsulates common system utilities and information retrieval
    methods.

    **static change_working_dir_to_new_temp_folder() -> str**

        Create a new temporary folder and set it as the working
        directory.

        :Returns:
            Path to the newly created temporary folder.

        :Return type:
            str

    **static change_working_dir_to_script_location() -> None**

        Set the current working directory to the script’s directory.

        Uses the caller’s file path, which may differ from the main
        script’s location.

    **static change_working_dir_to_temp_folder() -> None**

        Set the current working directory to the system’s temporary
        folder.

    **static change_working_dir_to_userprofile_folder(folder: str) ->
    None**

        Change the current working directory to a specified subfolder
        in the user’s home directory.

        :Parameters:
            **folder** (*str*) – Name of the subfolder to navigate to
            within the home directory.

        :Raises:
            **OSError** – If the operating system is unsupported.

    **static get_home_directory() -> str**

        Retrieve the path to the user’s home directory.

        :Returns:
            The absolute path to the user’s home directory.

        :Return type:
            str

    **static set_working_dir_to_main_script_location() -> None**

        Set the current working directory to the main script’s
        location.

        This considers whether the script is frozen (e.g.,
        PyInstaller) or running as a normal Python script.

**class aplustools.io.env.OperatingSystem(*values)**

    Bases: ``Enum``

    Used to differentiate the operating systems

    ``ANDROID = 'Android'``

    ``BSD = 'BSD'``

    ``DARWIN = 'Darwin'``

    ``GNU_LINUX = 'Linux'``

    ``IOS = 'iOS'``

    ``IPADOS = 'iPadOS'``

    ``NT = 'Windows'``

    ``UNKNOWN = 'Unknown'``

    **classmethod detect() -> Self**

        Detects the current OS and returns an OperatingSystem member.

**class aplustools.io.env.SystemTheme(*values)**

    Bases: ``Enum``

    Used to make system theme information standardized

    ``DARK = 1``

    ``LIGHT = 2``

    ``UNKNOWN = 0``

**aplustools.io.env.auto_repr(cls: type, *_, use_repr: bool = False)**

    Decorator that automatically generates a __repr__ method for a
    class.

**aplustools.io.env.auto_repr_with_privates(cls: type, use_repr: bool
= False)**

    Decorator that automatically generates a __repr__ method for a
    class, including all private attributes.

**aplustools.io.env.diagnose_shutdown_blockers(suggestions: bool =
True, return_result: bool = False) -> str | None**

    Diagnose potential blockers that may prevent the Python process
    from shutting down cleanly.

    This function checks for common conditions that may block a Python
    application from exiting, such as: - Active threads - Active child
    processes - Open files - Open network connections

    If any blockers are found, they will be listed along with
    suggestions for resolving them (if *suggestions=True*). The
    function can either print the results or return them as a string.

    :Parameters:
        *   **suggestions** (*bool*) – Whether to include suggestions
            for resolving the blockers. Defaults to True.

        *   **return_result** (*bool*) – Whether to return the results
            as a string instead of printing them. If True, returns the
            result; otherwise, it prints the result. Defaults to
            False.

    :Returns:
        A string describing the blockers if *return_result=True*, or
        *None* if the results are printed.
            If no blockers are found, a message indicating no issues
            is returned.

    :Return type:
        str | None

    -[ Example ]-

    >>> diagnose_shutdown_blockers(suggestions=True, return_result=False)
    Active threads: ['Thread-1', 'MainThread']
    Suggestion: Ensure all threads complete or are set as daemon threads.
    Active child processes: [12345, 12346]
    Suggestion: Ensure all child processes are properly terminated using process.terminate() or process.join().
    ...

    -[ Notes ]-

    *   This function uses the *threading*, *multiprocessing*, and
        *psutil* modules to inspect the current process’s threads,
        child processes, open files, and network connections.

    *   For proper cleanup, ensure that all resources (threads,
        processes, files, connections) are appropriately closed or
        terminated before attempting to shut down the Python process.

**aplustools.io.env.get_system() -> _BaseSystem**

    Gets the appropriate system instance based on the operating
    system.

**aplustools.io.env.is_accessible(path: str) -> bool**

    Check if a path is accessible (has read/write permissions).

    :Parameters:
        **path** – The path to be checked.

    :Returns:
        True if accessible, False otherwise.

**aplustools.io.env.is_compiled() -> bool**

    Detects if the code is running in a compiled environment and
    identifies the compiler used.

    This function checks for the presence of attributes and
    environment variables specific to common Python compilers,
    including PyInstaller, cx_Freeze, and py2exe. :return: bool

**aplustools.io.env.suppress_warnings()**

    Context manager to suppress warnings.


aplustools.io.fileio module
===========================

TBA

**class aplustools.io.fileio.BasicFDWrapper(fd: int, close_fd: bool =
True)**

    Bases: ``object``

    A wrapper for a file descriptor providing an interface similar to
    Python’s open().

    This class wraps an existing file descriptor and provides
    higher-level file operations like read, write, seek, and close.

    ``SEEK_CUR = 1``

    ``SEEK_END = 2``

    ``SEEK_SET = 0``

    **__init__(fd: int, close_fd: bool = True) -> None**

        Initializes the wrapper with the given file descriptor.

        :Parameters:
            **fd** (*int*) – The file descriptor to wrap.

    **close() -> None**

        Closes the file descriptor.

    **fileno() -> int**

        Returns the file descriptor.

        :Returns:
            The file descriptor.

        :Return type:
            int

    **isatty() -> bool**

        Checks if the file descriptor refers to a terminal.

        :Returns:
            True if the file descriptor refers to a terminal, False
            otherwise.

        :Return type:
            bool

    **read(size: int = -1) -> bytes**

        Reads up to ‘size’ bytes from the file descriptor.

        :Parameters:
            **size** (*int*) – The number of bytes to read. If -1,
            reads until EOF.

        :Returns:
            The bytes read from the file descriptor.

        :Return type:
            bytes

    **seek(offset: int, whence: int = 0) -> int**

        Moves the file descriptor’s read/write position.

        :Parameters:
            *   **offset** (*int*) – The position to move to.

            *   **whence** (*int*) – Optional argument. The reference
                point (SEEK_SET, SEEK_CUR, SEEK_END).

        :Returns:
            The new absolute position.

        :Return type:
            int

    **tell() -> int**

        Returns the current file position.

        :Returns:
            The current file offset.

        :Return type:
            int

    **truncate(size: int | None = None) -> None**

        Truncate the file to the specified size. If size is None,
        truncate the file at the current file position.

        :Parameters:
            **size** (*int** | **None*) – The size to truncate the
            file to.

    **write(data: str | bytes, *, encoding: str = 'UTF-8') -> int**

        Writes data to the file descriptor.

        :Parameters:
            *   **data** (*bytes** | **str*) – The data to write.

            *   **encoding** (*str*) – What encoding to use if the
                data isn’t in bytes

        :Returns:
            The number of bytes written.

        :Return type:
            int

**class aplustools.io.fileio.BasicFileLock(filepath: str,
check_interval: float = 0.1, open_mode: str | None = None)**

    Bases: ``object``

    A basic file locking mechanism for cross-process synchronization
    using lock files.

    This class provides a simple way to lock a file by creating a
    *.lock* file alongside the target file. It can be used as a
    context manager or manually engaged/disengaged.

    :Parameters:
        *   **filepath** (*str*) – The path of the file to lock.

        *   **check_interval** (*float**, **optional*) – Time (in
            seconds) to wait before re-checking the lock if it’s
            already held. Defaults to 0.1 seconds.

        *   **open_mode** (*str**, **optional*) – The mode to open the
            locked file. If None, the file is not opened. Defaults to
            None.

    ``filepath``

        The path of the file being locked.

        :Type:
            str

    ``lock_filepath``

        The path of the *.lock* file created for locking.

        :Type:
            str

    ``check_interval``

        Time interval to wait before checking the lock file again.

        :Type:
            float

    ``open_mode``

        The mode in which to open the file (if specified).

        :Type:
            str | None

    ``file``

        The opened file object (if opened).

        :Type:
            _ty.IO | _ty.BinaryIO | None

    **__init__(filepath: str, check_interval: float = 0.1, open_mode:
    str | None = None) -> None**

        Initializes the file lock for the given file path.

        :Parameters:
            *   **filepath** (*str*) – The path of the file to lock.

            *   **check_interval** (*float*) – Time (in seconds) to
                wait before checking the lock again if it’s already
                held.

            *   **open_mode** (*str** | **None*) – The mode in which
                to open the file (if applicable).

    **disengage() -> None**

        Manually release the lock by deleting the lock file if it
        exists.

    **engage() -> IO | BinaryIO | None**

        Manually acquire the lock by creating the lock file. If the
        lock file already exists, it waits until the lock is released.

    **is_locked() -> bool**

        Check if the file is currently locked by verifying the
        existence of the lock file.

        :Returns:
            True if the file is locked, False otherwise.

        :Return type:
            bool

**class aplustools.io.fileio.FileIOType(*args, **kwargs)**

    Bases: ``Protocol``

    A protocol defining the interface for file-like objects. This
    includes methods commonly found in Python’s file objects.

    **__init__(*args, **kwargs)**

    **close() -> None**

        Close the file. After closing, operations on the file object
        will fail.

    **fileno() -> int**

        Return the file descriptor associated with the file object.

    **flush() -> None**

        Flush the file’s internal buffer, ensuring data is written to
        disk.

    **read(n: int = -1) -> Any**

        Read up to n bytes from the file. If n is -1, read all
        available data.

    **seek(i: int, whence: int = 0) -> None**

        Move the file pointer to a specified location.

        Parameters: - i: The offset to move to. - whence: Optional,
        defaults to 0 (absolute positioning).

            1 (relative to the current position), or 2 (relative to
            the end of file).

    **write(t: Any) -> int**

        Write the given data to the file. Returns the number of bytes
        written.

**class aplustools.io.fileio.OSFileLock(filepath: str, open_flags: int
= 66)**

    Bases: ``object``

    A cross-platform file lock using OS-level locking mechanisms.

    This class locks a file for exclusive access, using
    platform-specific mechanisms like *fcntl* (Unix-like systems) or
    *msvcrt* (Windows). It can be used as a context manager or
    manually engaged/disengaged.

    :Parameters:
        *   **filepath** (*str*) – The path of the file to lock.

        *   **open_flags** (*int*) – The flags with which to open the
            file after locking.

    ``filepath``

        The path of the file to lock.

        :Type:
            str

    ``fd``

        The file descriptor when the lock is acquired, or None if not
        locked.

        :Type:
            int | None

    ``open_flags``

        The flags with which to open the file after locking (if any).

        :Type:
            int

    ``_system``

        System-specific lock manager (determined based on OS).

    **__init__(filepath: str, open_flags: int = 66) -> None**

        Initialize the file lock for the given filepath and set up
        system-specific locking.

        :Parameters:
            *   **filepath** (*str*) – The path of the file to lock.

            *   **open_flags** (*int** | **None*) – The flags with
                which to open the file after locking.

    **static convert_mode_to_flags(mode: Literal['r', 'rb', 'r+',
    'r+b', 'w', 'wb', 'w+', 'w+b', 'a', 'ab', 'a+', 'a+b']) -> int**

        Converts a Python file mode string to os.open flags.

        :Parameters:
            **mode** (*str*) – A file mode string like ‘r’, ‘w+’, ‘a’,
            etc.

        :Returns:
            The corresponding os.open flags.

        :Return type:
            int

    **disengage() -> None**

        Manually release the lock and close the file if it was opened.

    **engage() -> int**

        Manually acquire the lock and optionally open the file.

        :Returns:
            The opened file object (if *open_mode* is provided), or
            None.

        :Return type:
            _ty.IO | _ty.BinaryIO | None

    **is_locked() -> bool**

        Check if the file is currently locked using the
        system-specific lock manager.

        :Returns:
            True if the file is locked, False otherwise.

        :Return type:
            bool

**class aplustools.io.fileio.SafeFileWriter(path: str, open_func:
Callable[[str, str], FileIOType] | Type, mode: Literal['virtual',
'copy_on_close', 'switch_on_close'] = 'copy_on_close')**

    Bases: ``object``

    SafeFileWriter takes in a standard FileIO object with expected
    methods. It opens the original in write mode but doesn’t do
    anything with it. It expects the open() to bring its own locking
    for greater compatibility. The potential temporary file is opened
    in write mode too.

    There are three modes to choose from:

    *   virtual: All changes are written to a memory map.

    *   copy on close: All changes are written to a copy of the file
        which gets written to the original at close.

    *   switch on close: Same as copy on close but the files are
        switched instead. This method is error and

    corruption prone on Windows machines.

    We do not catch or convert any data read or written, you need to
    know what your open needs.

    Usage example: safe_f = SafeFileWriter(“./hello_world.txt”,
    os_open, ) safe_f.seek(0, 2) safe_f.write(b”Hello WORLD!”)  # As I
    know os_open only accepts binary data

    **__init__(path: str, open_func: Callable[[str, str], FileIOType]
    | Type, mode: Literal['virtual', 'copy_on_close',
    'switch_on_close'] = 'copy_on_close') -> None**

    **close() -> None**

        Close the SafeFileWriter, finalizing changes based on the
        mode.

    **fileno() -> int**

        Return the file descriptor associated with the current open
        file object.

        The file descriptor is an integer that uniquely identifies an
        open file and can be used with low-level system calls.

        Returns: - int: The file descriptor for the underlying file
        object.

    **flush() -> None**

        Flush the internal buffer, ensuring that all changes made to
        the file are written to the underlying storage.

        This is especially useful in buffered operations to avoid data
        loss in case of an unexpected termination.

    **read(n: int = -1) -> Any**

        Read data from the file or memory map.

        Parameters: - n: The number of bytes to read. Defaults to -1
        (read all).

        Returns: - The data read.

    **seek(i: int, whence: int = 0) -> None**

        Move the file pointer to a specified position.

        Parameters: - i (int): The offset to move to. - whence (int):
        Determines the reference point for the offset.

            *   0: Start of the file (default).

            *   1: Current position.

            *   2: End of the file.

        This method adjusts the current position in the file for
        subsequent read or write operations.

    **write(t: Any) -> int**

        Write data to the file or memory map.

        Parameters: - t: The data to write.

        Returns: - The number of bytes written.

**aplustools.io.fileio.is_fd_open(fd: int) -> bool**

    Check if a file descriptor is open.

    This function uses *os.fstat()* to determine if the given file
    descriptor is still open. If the file descriptor is valid and
    open, it returns *True*. If the file descriptor is closed or
    invalid, it returns *False*.


    Parameters:
    -----------

    fd : int
        The file descriptor to check.


    Returns:
    --------

    bool
        *True* if the file descriptor is open, *False* if it is
        closed.

**class aplustools.io.fileio.os_hyper_read(filepath: str, chunk_size:
int = 4194304, max_buffer_size: int = 16777216)**

    Bases: ``_FileLockMixin``

    A file descriptor-based reader class that reads data in chunks,
    uses a buffer, and manages file locking during read operations.

    This class handles reading from a file by acquiring a read lock
    when loading chunks of data into a buffer. The buffer is filled
    with chunks of data, and the file is read incrementally as needed.
    The read lock is released as soon as the chunk has been read to
    minimize the time the file is locked. The buffer will grow up to
    *max_buffer_size*, after which older data may be discarded if more
    data is read.

    **__init__(filepath: str, chunk_size: int = 4194304,
    max_buffer_size: int = 16777216) -> None**

    **close() -> None**

        Clean up the file descriptor and release any held locks.

        This method ensures that the file descriptor is properly
        closed and any locks are released when the object is deleted.

    **get_chunk_size() -> int**

        Get the current chunk size.


        Returns:
        --------

        int
            The size of each memory-mapped chunk.

    **get_max_buffer_size() -> int**

        Get the current maximum buffer size.


        Returns:
        --------

        int
            The maximum size of the buffer.

    **read(length: int) -> bytes**

        Read a specific length of data from the buffer.

        This method reads the requested number of bytes from the
        buffer. If the buffer does not have enough data, it will load
        more chunks from the file until the requested length is
        fulfilled.


        Parameters:
        -----------

        length : int
            The number of bytes to read.


        Returns:
        --------

        bytes
            The bytes read from the buffer.

    **seek(offset: int) -> None**

        Set the read position in the file to the given offset.


        Parameters:
        -----------

        offset : int
            The new read position, must be within the file size.


        Raises:
        -------

        ValueError
            If the offset is outside the file bounds.

    **set_chunk_size(new_chunk_size: int) -> None**

        Set a new chunk size for memory mapping.


        Parameters:
        -----------

        new_chunk_size : int
            The new chunk size to be used for memory mapping.


        Raises:
        -------

        ValueError
            If the new chunk size is less than or equal to zero.

    **set_max_buffer_size(new_max_buffer_size: int) -> None**

        Set a new maximum buffer size for memory mapping.


        Parameters:
        -----------

        new_max_buffer_size : int
            The new maximum buffer size to be used.


        Raises:
        -------

        ValueError
            If the new buffer size is less than or equal to zero.

    **tell() -> int**

        Get the current read position in the file.


        Returns:
        --------

        int
            The current position of the file pointer.

**class aplustools.io.fileio.os_hyper_write(filepath: str, chunk_size:
int = 4194304, max_buffer_size: int = 16777216)**

    Bases: ``_FileLockMixin``

    A file descriptor-based writer class that uses memory-mapped I/O
    (mmap) for efficient partial reads and writes with batching,
    supporting buffered writes in chunks.

    This class manages file writes by memory-mapping regions of the
    file, writing data in chunks, and efficiently managing file
    locking. The class handles both reading and writing via mmap,
    ensuring only the necessary portions of the file are locked and
    mapped into memory at any given time.

    **__init__(filepath: str, chunk_size: int = 4194304,
    max_buffer_size: int = 16777216) -> None**

    **close() -> None**

        Ensure the file is properly closed and the memory-mapped
        region is flushed upon deletion.

        This method flushes any dirty memory-mapped regions, closes
        the mmap object, and releases any locks held on the file
        before closing the file descriptor.

    **get_chunk_size() -> int**

        Get the current chunk size.


        Returns:
        --------

        int
            The size of each memory-mapped chunk.

    **get_max_buffer_size() -> int**

        Get the current maximum buffer size.


        Returns:
        --------

        int
            The maximum size of the buffer.

    **read(length: int) -> bytes**

        Read data from the file using the memory-mapped region.


        Parameters:
        -----------

        length : int
            The number of bytes to read from the file.


        Returns:
        --------

        bytes
            The data read from the file.

    **seek(offset: int, whence: int = 0) -> None**

        Set the file pointer to a specific position.


        Parameters:
        -----------

        offset : int
            The new position to set the file pointer.

        whence : int, optional
            The reference point for the offset, by default 0 (start of
            file).

    **set_chunk_size(new_chunk_size: int) -> None**

        Set a new chunk size for memory mapping.


        Parameters:
        -----------

        new_chunk_size : int
            The new chunk size to be used for memory mapping.


        Raises:
        -------

        ValueError
            If the new chunk size is less than or equal to zero.

    **set_max_buffer_size(new_max_buffer_size: int) -> None**

        Set a new maximum buffer size for memory mapping.


        Parameters:
        -----------

        new_max_buffer_size : int
            The new maximum buffer size to be used.


        Raises:
        -------

        ValueError
            If the new buffer size is less than or equal to zero.

    **tell() -> int**

        Get the current position in the memory-mapped file.


        Returns:
        --------

        int
            The current file pointer position.

    **write(data: bytes) -> None**

        Write data to the file using the memory-mapped region.

        This method writes data to the memory-mapped region, remapping
        the region as needed if the buffer is full or the write
        extends beyond the current region.


        Parameters:
        -----------

        data : bytes
            The data to write to the file.

**class aplustools.io.fileio.os_open(filepath: str, mode: Literal['r',
'rb', 'r+', 'r+b', 'w', 'wb', 'w+', 'w+b', 'a', 'ab', 'a+', 'a+b'] =
'r', *_, buffer_size: int = 500, flags_overwrite: int | None = None)**

    Bases: `BasicFDWrapper <#aplustools.io.fileio.BasicFDWrapper>`_

    A simplified wrapper that combines the functionality of OSFileLock
    and BasicFDWrapper, allowing you to work with file locking in a
    manner similar to Python’s built-in open() function.

    The os_open class ensures that the file is exclusively locked
    using OS-specific file locks, preventing other processes from
    accessing the file while it is in use. It provides an easy
    interface for file operations with automatic locking, useful in
    scenarios where concurrent access to files needs to be controlled.

    This class extends BasicFDWrapper, which handles low-level file
    descriptor management, and uses OSFileLock to manage the exclusive
    locking mechanism.

    :Parameters:
        *   **filepath** (*str*) – The path to the file that should be
            locked and opened.

        *   **mode** (*str*) – The file access mode (e.g., “r” for
            reading, “w” for writing). Defaults to “r”.

        *   **buffer_size** (*int*) – The size of the write buffer.

    -[ Example ]-

    with os_open(“/path/to/file”, “r”) as file:
        content = file.read()

    ``APPEND = 1024``

    ``BINARY = 0``

    ``CREAT = 64``

    ``RDWR = 2``

    ``TRUNC = 512``

    ``WRONLY = 1``

    **__init__(filepath: str, mode: Literal['r', 'rb', 'r+', 'r+b',
    'w', 'wb', 'w+', 'w+b', 'a', 'ab', 'a+', 'a+b'] = 'r', *_,
    buffer_size: int = 500, flags_overwrite: int | None = None) ->
    None**

        Initializes the wrapper with the given file descriptor.

        :Parameters:
            **fd** (*int*) – The file descriptor to wrap.


Module contents
===============

TBA

**class aplustools.io.SingletonMeta**

    Bases: ``type``

    Metaclass to make UnifiedRequestHandlerAdvanced a Singleton.
