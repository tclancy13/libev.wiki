Libev knows three classes of errors: operating system errors, usage errors and internal errors (bugs).

When libev catches an operating system error it cannot handle (for example a system call indicating a condition libev cannot fix), it calls the callback set via `ev_set_syserr_cb`, which is supposed to fix the problem or abort. The default is to print a diagnostic message and to call `abort()`.

When libev detects a usage error such as a negative timer interval, then it will print a diagnostic message and abort (via the `assert` mechanism, so `NDEBUG` will disable this checking): these are programming errors in the libev caller and need to be fixed there.

Via the `EV_FREQUENT` macro you can compile in and/or enable extensive consistency checking code inside libev that can be used to check for internal inconsistencies, usually caused by application bugs.

Libev also has a few internal error-checking assertions. These do not trigger under normal circumstances, as they indicate either a bug in libev or worse.