# chez-a-sync

This is the chez-a-sync package.  It provides both an asynchronous
event loop for chez scheme, and coroutines to enable an event loop
(including other event loops) to be used with 'await' semantics to
deal with inversion of control - otherwise known as "callback hell".

The chez-a-sync package is provided in three library files:
* [[(a-sync coroutines)|coroutines]] - provides coroutines for await semantics on asynchronous events
* [[(a-sync event-loop)|event loop]] - provides an event loop for asynchronous events
* [[(a-sync monotonic-time)|monotonic time]] - enables monotonic time to be used for timeouts
* [[(a-sync gnome-glib)|gnome glib]] - provides some convenience await procedures for the glib main loop
* [[(a-sync compose)|compose]] - provides the compose-a-sync macro interface for the a-sync coroutines
