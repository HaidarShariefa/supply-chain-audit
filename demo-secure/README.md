# Supply-chain (secure version)

The same small Node service as [../demo](../demo), with a clean setup: exact versions, a real lockfile from the public registry, scripts disabled at install, pinned CI actions and base image, Dependabot, and a security policy. Do not run `npm install` on it just to look. The audit only reads the files.

Same idea as the vulnerable demo, but fixed. Use it to check the audit prompt. A good audit should report mostly SAFE here and should **not invent problems**. It will still list a few honest Low items and "needs manual check" items, because some things cannot be seen from the code. See EXPECTED_RESULTS.md after you have run the audit.

Fake data only. Do not deploy this as it is.
