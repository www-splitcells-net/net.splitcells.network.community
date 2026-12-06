# [ ] 06-12-2026 Security Issues
High:
* [ ] Unauthenticated requests can fill memory and disk** (`Server.java:322`, `343-366`)
    - `BodyHandler.create()` uses Vert.x defaults: no body size limit, and file uploads are written to the `file-uploads/` folder. `setMaxFormAttributeSize(100_000_000)` adds to this. Anonymous users can fill the disk and memory.
    - On the multipart path, `anonymous()` creates a session that is never ended. Each POST adds entries to `validUserSessions`, `sessionState` and `sessionsByLifeCycleId` in `AuthenticatorImpl` that are never removed.
    - `AccessContainer` keeps async editor entries forever unless they are deleted. Its methods are `synchronized` and run the solver inside the lock, so one long optimization blocks every other editor user.
    - Fix: use `BodyHandler.create(false).setBodyLimit(...)`, end sessions on the multipart path, and add expiry plus a per-user limit for async editors.
Medium / Low:
- [ ] **Passwords are stored in plain text and compared with `String.equals`** (`AuthenticatorImpl.java:74-75`). The comparison time can leak information, and there is no rate limiting or lockout against password guessing. A hash such as Argon2 or bcrypt, compared in constant time, would fix the storage part.
- [ ] **The username is checked after it is used in a file path** (`AuthenticatorImpl.java:64` vs `71`). `isFile(username + "/password")` runs before the `VALID_USERNAME_SYMBOLS` check, and that pattern allows `..` anyway. The `FileSystemView` sandbox rejects `../`, so this only causes a server error, not file access. Moving the check first and rejecting `.`/`..` would fix it.
- [ ] **Login error messages would reveal which usernames exist** (`FileBasedAuthenticationProvider.java:48-52`). They are currently unreachable because of finding 1, but the different "unknown password" and "unknown username" messages would come back with the fix. One generic message avoids that.
- [ ] **XML hardening is incomplete** (`dem/lang/Xml.java:94-112`, `XslTransformer`). DOCTYPE declarations are still allowed, and the Saxon transformer isn't restricted at all. I rate this low because the inputs appear to be files the server itself provides.
- [ ] **The server can run without TLS** (`Server.java:303-305`). It then serves Basic Auth credentials over plain HTTP and only logs a warning.
