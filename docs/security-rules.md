# Security rules

A stage is not finished until its attack tests pass.

1. The user comes from the login session, never from the request.
2. Every query for user data filters by that user.
3. SQL values are always sent as parameters, never joined into the text.
4. Keys stay on the server, in environment variables.
5. Passwords use Argon2id from crypto.awslc. Login attempts are limited.
6. Session cookies are HttpOnly, Secure, SameSite=Strict, and expire.
7. AI replies are shown as plain text, never as HTML or Markdown.
8. Every input has a size limit. Every public route has a rate limit.
9. Error messages are generic. Prompts and private values are never logged.
10. If a check fails or crashes, the request is blocked.

Limits: Blood is pre-alpha and its HTTP code is unaudited. Fake data only.
