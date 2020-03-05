# Memory Leaks

Artanis has some behavior that lead to kotatsu taking up your entire memory after serving files.

What worked for me is changing the following in the artanis conf file:

```
## Whether to use Linux specified sendfile interface.
## server.sendfile = <boolean>
server.sendfile = true
```