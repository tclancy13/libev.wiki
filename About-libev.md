Libev is an event loop: you register interest in certain events (such as a file descriptor being readable or a timeout occurring), and it will manage these event sources and provide your program with events.

To do this, it must take more or less complete control over your process (or thread) by executing the event loop handler, and will then communicate events via a callback mechanism.

You register interest in certain events by registering so-called event watchers, which are relatively small C structures you initialise with the details of the event, and then hand it over to libev by starting the watcher.

### Features
Libev supports `select`, `poll`, the Linux-specific aio and `epoll` interfaces, the BSD-specific `kqueue` and the Solaris-specific event port mechanisms for file descriptor events (`ev_io`), the Linux `inotify` interface (for `ev_stat`), Linux eventfd/signalfd (for faster and cleaner inter-thread wakeup (`ev_async`)/signal handling (`ev_signal`)) relative timers (`ev_timer`), absolute timers with customised rescheduling (`ev_periodic`), synchronous signals (`ev_signal`), process status change events (`ev_child`), and event watchers dealing with the event loop mechanism itself (`ev_idle`, `ev_embed`, `ev_prepare` and `ev_check` watchers) as well as file watchers (`ev_stat`) and even limited support for fork events (`ev_fork`).

### Conventions
Libev is very configurable. In this manual the default (and most common) configuration will be described, which supports multiple event loops. For more info about various configuration options please have a look at **Embed** section in this manual. If libev was configured without support for multiple event loops, then all functions taking an initial argument of name `loop` (which is always of type `struct ev_loop *`) will not have this argument.

### Time Representation
Libev represents time as a single floating point number, representing the (fractional) number of seconds since the (POSIX) epoch (in practice somewhere near the beginning of 1970, details are complicated, don't ask). This type is called `ev_tstamp`, which is what you should use too. It usually aliases to the `double` type in C. When you need to do any calculations on it, you should treat it as some floating point value.

Unlike the name component _stamp_ might indicate, it is also used for time differences (e.g. delays) throughout libev.