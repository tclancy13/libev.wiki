These functions can be called anytime, even before initialising the library in any way.

<dl>
<dt>ev_tstamp ev_time()</dt>
<dd>Returns the current time as libev would use it. Please note that the ev_now function is usually faster and also often returns the timestamp you actually want to know. Also interesting is the combination of <code>ev_now_update</code> and <code>ev_now</code>.</dd>
<dt><code class="highlight highlight-source-c">ev_sleep(ev_tstamp interval)</code></dt>
<dd>Sleep for the given interval: The current thread will be blocked until either it is interrupted or the given time interval has passed (approximately - it might return a bit earlier even if not interrupted). Returns immediately if `interval <= 0`.</dd>
</dl>

... Basically this is a sub-second-resolution `sleep ()`.

... The range of the `interval` is limited - libev only guarantees to work with sleep times of up to one day (`interval <= 86400`).

int ev_version_major ()
int ev_version_minor ()
You can find out the major and minor ABI version numbers of the library you linked against by calling the functions ev_version_major and ev_version_minor. If you want, you can compare against the global symbols EV_VERSION_MAJOR and EV_VERSION_MINOR, which specify the version of the library your program was compiled against.

These version numbers refer to the ABI version of the library, not the release version.

Usually, it's a good idea to terminate if the major versions mismatch, as this indicates an incompatible change. Minor versions are usually compatible to older versions, so a larger minor version alone is usually not a problem.

Example: Make sure we haven't accidentally been linked against the wrong version (note, however, that this will not detect other ABI mismatches, such as LFS or reentrancy).

assert (("libev version mismatch",
         ev_version_major () == EV_VERSION_MAJOR
         && ev_version_minor () >= EV_VERSION_MINOR));
unsigned int ev_supported_backends ()
Return the set of all backends (i.e. their corresponding EV_BACKEND_* value) compiled into this binary of libev (independent of their availability on the system you are running on). See ev_default_loop for a description of the set values.

Example: make sure we have the epoll method, because yeah this is cool and a must have and can we have a torrent of it please!!!11

assert (("sorry, no epoll, no sex",
         ev_supported_backends () & EVBACKEND_EPOLL));
unsigned int ev_recommended_backends ()
Return the set of all backends compiled into this binary of libev and also recommended for this platform, meaning it will work for most file descriptor types. This set is often smaller than the one returned by ev_supported_backends, as for example kqueue is broken on most BSDs and will not be auto-detected unless you explicitly request it (assuming you know what you are doing). This is the set of backends that libev will probe for if you specify no backends explicitly.

unsigned int ev_embeddable_backends ()
Returns the set of backends that are embeddable in other event loops. This value is platform-specific but can include backends not available on the current system. To find which embeddable backends might be supported on the current system, you would need to look at ev_embeddable_backends () & ev_supported_backends (), likewise for recommended ones.

See the description of ev_embed watchers for more info.

ev_set_allocator (void *(*cb)(void *ptr, long size) throw ())
Sets the allocation function to use (the prototype is similar - the semantics are identical to the realloc C89/SuS/POSIX function). It is used to allocate and free memory (no surprises here). If it returns zero when memory needs to be allocated (size != 0), the library might abort or take some potentially destructive action.

Since some systems (at least OpenBSD and Darwin) fail to implement correct realloc semantics, libev will use a wrapper around the system realloc and free functions by default.

You could override this function in high-availability programs to, say, free some memory if it cannot allocate memory, to use a special allocator, or even to sleep a while and retry until some memory is available.

Example: The following is the realloc function that libev itself uses which should work with realloc and free functions of all kinds and is probably a good basis for your own implementation.

static void *
ev_realloc_emul (void *ptr, long size) EV_NOEXCEPT
{
  if (size)
    return realloc (ptr, size);

  free (ptr);
  return 0;
}
Example: Replace the libev allocator with one that waits a bit and then retries.

static void *
persistent_realloc (void *ptr, size_t size)
{
  if (!size)
    {
      free (ptr);
      return 0;
    }

  for (;;)
    {
      void *newptr = realloc (ptr, size);

      if (newptr)
        return newptr;

      sleep (60);
    }
}

...
ev_set_allocator (persistent_realloc);
ev_set_syserr_cb (void (*cb)(const char *msg) throw ())
Set the callback function to call on a retryable system call error (such as failed select, poll, epoll_wait). The message is a printable string indicating the system call or subsystem causing the problem. If this callback is set, then libev will expect it to remedy the situation, no matter what, when it returns. That is, libev will generally retry the requested operation, or, if the condition doesn't go away, do bad stuff (such as abort).

Example: This is basically the same thing that libev does internally, too.

static void
fatal_error (const char *msg)
{
  perror (msg);
  abort ();
}

...
ev_set_syserr_cb (fatal_error);
ev_feed_signal (int signum)
This function can be used to "simulate" a signal receive. It is completely safe to call this function at any time, from any context, including signal handlers or random threads.

Its main use is to customise signal handling in your process, especially in the presence of threads. For example, you could block signals by default in all threads (and specifying EVFLAG_NOSIGMASK when creating any loops), and in one thread, use sigwait or any other mechanism to wait for signals, then "deliver" them to libev by calling ev_feed_signal.