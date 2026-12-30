# Bump filelock from 4.2.4 to 4.3.0

Pull request #1

- Auteur : dependabot
- État : MERGED
- Créée : 2026-12-06T21:37:43Z
- Mise à jour : 2026-12-07T05:01:38Z
- Fermée : 2026-12-07T05:01:30Z
- Fusionnée : 2026-12-07T05:01:29Z
- Fusionnée par : 4e4c52
- Branche : `dependabot/uv/filelock-4.3.0` vers `main`
- Commit de fusion : `358aa2064b7a721a9ddd9c9e0dca55df98643550`
- Checks : aucun
- Labels : dependencies, python:uv
- URL d'origine : https://github.com/sxnlabs/correction-detector-benchmark/pull/1

## Description

Bumps [filelock](https://github.com/tox-dev/filelock) from 4.2.4 to 4.3.0.
<details>
<summary>Release notes</summary>
<p><em>Sourced from <a href="https://github.com/tox-dev/filelock/releases">filelock's releases</a>.</em></p>
<blockquote>
<h2>4.3.0</h2>
<p><!-- raw HTML omitted --><!-- raw HTML omitted --></p>
<h3>Features</h3>
<ul>
<li>On Windows, <code>release_with_timeout</code> limits the caller's wait for release. If it raises <code>ReleasePendingError</code>, call <code>wait</code> on the exception from any thread for the result. On POSIX, release is synchronous (<a href="https://redirect.github.com/tox-dev/filelock/pull/1107">#1107</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>. (<a href="https://redirect.github.com/tox-dev/filelock/pull/1100">#1100</a>)</li>
</ul>
<p><!-- raw HTML omitted --><!-- raw HTML omitted --></p>
<h3>Bug fixes</h3>
<ul>
<li><code>lock_descriptor</code> raises <code>TypeError</code> unless <code>blocking</code> is a <code>bool</code> (<a href="https://redirect.github.com/tox-dev/filelock/pull/969">#969</a>) by <a href="https://github.com/feiiiiii5"><code>@​feiiiiii5</code></a> and <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>.</li>
<li>On POSIX filesystems with atomic exchange, <code>SoftFileLock</code> restores a live marker after an interrupted exchange and removes its own unfinished marker during cleanup (<a href="https://redirect.github.com/tox-dev/filelock/pull/1080">#1080</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>. (<a href="https://redirect.github.com/tox-dev/filelock/pull/993">#993</a>)</li>
<li>Unix soft fallback markers exclude group and other writes even on filesystems without atomic exchange (<a href="https://redirect.github.com/tox-dev/filelock/pull/1057">#1057</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>. (<a href="https://redirect.github.com/tox-dev/filelock/pull/994">#994</a>)</li>
<li><code>SoftFileLock</code>, <code>MarkerSoftFileLock</code> and <code>SoftFileLease</code> remove empty markers after a signal interrupts marker creation or stale-marker replacement (<a href="https://redirect.github.com/tox-dev/filelock/pull/1049">#1049</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>. (<a href="https://redirect.github.com/tox-dev/filelock/pull/996">#996</a>)</li>
<li>Unix locks select the soft fallback per resolved path, including after a directory change. The lock keeps its Unix type and supports <code>pid</code>, <code>is_lock_held_by_us</code>, <code>break_lock()</code> and <code>lifetime</code> during fallback (<a href="https://redirect.github.com/tox-dev/filelock/pull/1057">#1057</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>. (<a href="https://redirect.github.com/tox-dev/filelock/pull/1000">#1000</a>)</li>
<li>On POSIX, <code>ReadWriteLock</code> and <code>AsyncReadWriteLock</code> raise <code>RuntimeError</code> in detected subinterpreters, including <code>InterpreterPoolExecutor</code> workers and mod_wsgi or uWSGI subinterpreters. Use the main interpreter or a separate process. Detection on embedded CPython 3.11 requires <code>_xxsubinterpreters</code> or <code>ctypes</code> access to the interpreter C API (<a href="https://redirect.github.com/tox-dev/filelock/pull/1106">#1106</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>. (<a href="https://redirect.github.com/tox-dev/filelock/pull/1003">#1003</a>)</li>
<li>On Windows, <code>SoftFileLock</code> treats a symlink as an occupied marker and leaves its target untouched (<a href="https://redirect.github.com/tox-dev/filelock/pull/1049">#1049</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>. (<a href="https://redirect.github.com/tox-dev/filelock/pull/1009">#1009</a>)</li>
<li><code>SoftFileLock</code> and <code>SoftFileLease</code> clean up markers and descriptors across interrupted acquires and releases. POSIX unlink errors propagate, with a retry after close on filesystems that require it. Retry <code>release</code> if a timeout interrupts restoration of a displaced marker (<a href="https://redirect.github.com/tox-dev/filelock/pull/1062">#1062</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>. (<a href="https://redirect.github.com/tox-dev/filelock/pull/1014">#1014</a>)</li>
<li>A singleton shared by relative and absolute paths refuses acquisition if a directory change redirects its stored lock path (<a href="https://redirect.github.com/tox-dev/filelock/pull/1098">#1098</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>. (<a href="https://redirect.github.com/tox-dev/filelock/pull/1018">#1018</a>)</li>
<li><code>ReadWriteLock</code> raises <code>RuntimeError</code> if a directory change redirects a singleton's cached database path (<a href="https://redirect.github.com/tox-dev/filelock/pull/1058">#1058</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>. (<a href="https://redirect.github.com/tox-dev/filelock/pull/1019">#1019</a>)</li>
<li><code>SoftFileLock</code>, <code>MarkerSoftFileLock</code> and <code>SoftFileLease</code> remove their pending recovery marker even if another process replaces the break name during rollback (<a href="https://redirect.github.com/tox-dev/filelock/pull/1082">#1082</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>. (<a href="https://redirect.github.com/tox-dev/filelock/pull/1025">#1025</a>)</li>
<li>Single-threaded SQLite read and write lock waits allow Python signal handlers to run. Waiting writers keep their place ahead of new readers (<a href="https://redirect.github.com/tox-dev/filelock/pull/1105">#1105</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>. (<a href="https://redirect.github.com/tox-dev/filelock/pull/1027">#1027</a>)</li>
<li>On POSIX, <code>SoftFileLock</code> tries to leave a one-byte recovery record if a full filesystem prevents marker cleanup. With atomic exchange, a later caller can reclaim it when space is available (<a href="https://redirect.github.com/tox-dev/filelock/pull/1101">#1101</a>) by <a href="https://github.com/Yshuro"><code>@​Yshuro</code></a> and <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>. (<a href="https://redirect.github.com/tox-dev/filelock/pull/1029">#1029</a>)</li>
<li>Windows soft-lock recovery no longer reads <code>proc/self/ns/pid</code> from the drive root when identifying a marker's host (<a href="https://redirect.github.com/tox-dev/filelock/pull/1036">#1036</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>.</li>
<li>On Unix filesystems without <code>flock</code>, waiters can reclaim an interrupted acquire's recovery marker after two seconds if atomic exchange and space for the marker are available (<a href="https://redirect.github.com/tox-dev/filelock/pull/1057">#1057</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>. (<a href="https://redirect.github.com/tox-dev/filelock/pull/1046">#1046</a>)</li>
<li><code>SoftReadWriteLock</code> recreates a missing generation directory during read or write acquisition, even if a holder record survives (<a href="https://redirect.github.com/tox-dev/filelock/pull/1103">#1103</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>. (<a href="https://redirect.github.com/tox-dev/filelock/pull/1102">#1102</a>)</li>
<li>On POSIX, soft locks close the inspection descriptor if opening an existing marker is interrupted (<a href="https://redirect.github.com/tox-dev/filelock/pull/1113">#1113</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>. (<a href="https://redirect.github.com/tox-dev/filelock/pull/1111">#1111</a>)</li>
<li>Unix locks can use the soft fallback when the directory denies the temporary probe and atomic exchange is unavailable. If native locking works there, new lock files exclude group and other writes by default. Set <code>mode=0o660</code> for group sharing. The probe removes its temporary name before testing and closes its descriptor on interruption (<a href="https://redirect.github.com/tox-dev/filelock/pull/1115">#1115</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>. (<a href="https://redirect.github.com/tox-dev/filelock/pull/1112">#1112</a>)</li>
<li><code>ReadWriteLock</code> prevents database redirection in shared, non-sticky directories by placing its hard link in a fresh private directory. Cleanup recognizes older link layouts (<a href="https://redirect.github.com/tox-dev/filelock/pull/1096">#1096</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>.</li>
<li><code>AsyncFileLock</code>, <code>AsyncReadWriteLock</code> and <code>AsyncSoftReadWriteLock</code> discard executor calls whose submission failed. A queued release can no longer drop a later task's lock (<a href="https://redirect.github.com/tox-dev/filelock/pull/986">#986</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>.</li>
<li><code>SoftReadWriteLock</code> scans up to 256 orphan holder records and 256 temporary files per sweep, resuming where it stopped. Each listing removes up to 256 obsolete generations. The lock raises a protocol error above 65,536 generation entries (<a href="https://redirect.github.com/tox-dev/filelock/pull/1097">#1097</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>.</li>
<li><code>SoftReadWriteLock</code> uses fixed-size fingerprints to bound memory use per holder record during cleanup (<a href="https://redirect.github.com/tox-dev/filelock/pull/1097">#1097</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>.</li>
<li><code>StrictSoftFileLock</code> backs off above 1,024 public claims and raises <code>SoftFileLockProtocolError</code> above 16,380 directory entries before publication. Sentinel cleanup counts only the lock's own records (<a href="https://redirect.github.com/tox-dev/filelock/pull/1040">#1040</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>.</li>
<li><code>StrictSoftFileLock</code> creates sentinels and claims without group or other write permissions. Run <code>chmod go-w</code> on older writable sentinels. On Linux, a contender waits if <code>fs.protected_hardlinks</code> prevents it from probing another account's claim (<a href="https://redirect.github.com/tox-dev/filelock/pull/985">#985</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>.</li>
<li><code>Timeout</code> and <code>lock_path_occupant</code> now escape control characters and other bytes outside printable non-space ASCII in recorded hostnames (<a href="https://redirect.github.com/tox-dev/filelock/pull/1090">#1090</a>) by <a href="https://github.com/radhika1314"><code>@​radhika1314</code></a> and <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>.</li>
<li>A <code>SoftReadWriteLock</code> heartbeat checks the holder token before writing. If another file replaces the record and reuses its inode, the lock reports a lost hold (<a href="https://redirect.github.com/tox-dev/filelock/pull/982">#982</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>.</li>
<li>A <code>SoftReadWriteLock</code> waiter paused past <code>stale_threshold</code> gets a fresh token so cleanup of its old record cannot remove the new hold (<a href="https://redirect.github.com/tox-dev/filelock/pull/1097">#1097</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>.</li>
<li>A failed acquire rolls back its own nesting level. Releasing that level from a hook or signal handler raises <code>RuntimeError</code>. Balanced nested holds still work. Retrying an interrupted release on a shared instance affects only the original hold. An indefinite acquire raises <code>RuntimeError</code> if a signal handler returns holding the same path through another instance (<a href="https://redirect.github.com/tox-dev/filelock/pull/1060">#1060</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>.</li>
<li>A forked child with its parent's numeric PID in another Linux PID namespace preserves the parent's locks and private SQLite database link (<a href="https://redirect.github.com/tox-dev/filelock/pull/1075">#1075</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>.</li>
<li>After an ambiguous Unix unlock error, <code>FileLock</code> rejects reentrant acquires until an explicit <code>release()</code> retry resolves the hold (<a href="https://redirect.github.com/tox-dev/filelock/pull/1098">#1098</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>.</li>
<li>Async reader/writer wrappers sharing a lock serve waiting writers in arrival order, ahead of new readers. Returning writers rejoin at the back (<a href="https://redirect.github.com/tox-dev/filelock/pull/1073">#1073</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>.</li>
<li>At interpreter exit, <code>SoftReadWriteLock</code> keeps holds owned by live daemon threads. <code>AsyncSoftReadWriteLock</code> keeps holds whose event loops are still running (<a href="https://redirect.github.com/tox-dev/filelock/pull/1048">#1048</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>.</li>
<li>Canceling an <code>AsyncFileLock</code> release still decrements the lock counter after the active transition finishes (<a href="https://redirect.github.com/tox-dev/filelock/pull/1051">#1051</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>.</li>
<li>Closing an async reader/writer wrapper stops its contended acquires on the next poll, even if another singleton wrapper is waiting (<a href="https://redirect.github.com/tox-dev/filelock/pull/1073">#1073</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>.</li>
<li>Closing an async reader/writer wrapper wakes tasks waiting on that wrapper even if another singleton wrapper holds the lock (<a href="https://redirect.github.com/tox-dev/filelock/pull/1073">#1073</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>.</li>
<li>During shutdown, another thread's <code>release(force=True)</code> preserves the main thread's thread-local hold, including during <code>atexit</code> callbacks (<a href="https://redirect.github.com/tox-dev/filelock/pull/1098">#1098</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>.</li>
<li>If an async reader/writer acquire succeeds during close, it waits for close to finish. A successful close releases the hold and the acquire raises the closed error. If close fails while the lock is held, the task receives the hold (<a href="https://redirect.github.com/tox-dev/filelock/pull/1073">#1073</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>.</li>
<li>In a sticky Unix directory such as <code>/tmp</code>, <code>ReadWriteLock</code> raises <code>PermissionError</code> unless the caller or directory owner owns the database (<a href="https://redirect.github.com/tox-dev/filelock/pull/970">#970</a>) by <a href="https://github.com/radhika1314"><code>@​radhika1314</code></a> and <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>.</li>
<li>In sticky directories, locks reject files and protocol directories whose ownership is ambiguous because Linux reports the overflow UID (<a href="https://redirect.github.com/tox-dev/filelock/pull/977">#977</a>) by <a href="https://github.com/gaborbernat"><code>@​gaborbernat</code></a>.</li>
</ul>
<!-- raw HTML omitted -->
</blockquote>
<p>... (truncated)</p>
</details>
<details>
<summary>Changelog</summary>
<p><em>Sourced from <a href="https://github.com/tox-dev/filelock/blob/main/docs/changelog.rst">filelock's changelog</a>.</em></p>
<blockquote>
<p>###########
Changelog
###########</p>
<p>.. towncrier-draft-entries:: Unreleased</p>
<p>.. towncrier release notes start</p>
<p>.. _release-4-3-3:</p>
<hr />
<p>4.3.3 (2026-12-04)</p>
<hr />
<p>.. _release-4-3-3-fixed:</p>
<h1>Fixed</h1>
<ul>
<li>An async lock acquired in a task that has since finished, such as with <code>asyncio.run(lock.acquire())</code>, is released
again when the lock is garbage collected while held. Self-deadlock detection kept a strong reference to that task,
whose result references the lock, so the lock was never finalized and stayed held until the process exited
(:pr:<code>1150</code>) by :user:<code>vinilpolepalli</code>.</li>
<li>On POSIX, if an exhausted disk quota prevents :class:<code>~filelock.SoftFileLock</code> from removing a failed marker, cleanup
tries to leave a one-byte record, as it already does for a full filesystem. On filesystems with atomic exchange, a
later caller can reclaim it once space is available (:pr:<code>1147</code>) by :user:<code>darrenhuai</code> and :user:<code>gaborbernat</code>.</li>
<li>Singleton locks and :class:<code>~filelock.SoftFileLease</code> singletons accept the same bound method passed again as
<code>on_acquired</code> or <code>on_compromise</code>, instead of treating each attribute access as a different callback. A built-in
bound method, such as <code>records.append</code>, still has to be the same saved object (:pr:<code>1139</code>) by :user:<code>feiiiiii5</code>,
:user:<code>gaborbernat</code> and :user:<code>LemonCondor</code>.</li>
</ul>
<p>.. _release-4-3-3-security:</p>
<h1>Security</h1>
<ul>
<li>On Unix, when creating the lock file is denied, :class:<code>~filelock.FileLock</code> no longer follows a symlink at the lock
path to decide whether the file exists. Another account that swaps one in can no longer learn from how <code>acquire()</code>
fails whether the symlink's target exists for the locking account. Such a symlink now fails with <code>ELOOP</code> whatever it
points to (:pr:<code>1144</code>) by :user:<code>gaborbernat</code>.</li>
</ul>
<p>.. _release-4-3-3-performance:</p>
<h1>Performance</h1>
<ul>
<li>Importing filelock no longer slows every audited call in the process, such as <code>id()</code>: the fork-safety audit hook is
installed on first lock use instead of at import (:pr:<code>1152</code>) by :user:<code>gaborbernat</code>.</li>
</ul>
<p>.. _release-4-3-2:</p>
<!-- raw HTML omitted -->
</blockquote>
<p>... (truncated)</p>
</details>
<details>
<summary>Commits</summary>
<ul>
<li><a href="https://github.com/tox-dev/filelock/commit/54e61ea35b50a067274d6a04300dad86b341cc5a"><code>54e61ea</code></a> release 4.3.0</li>
<li><a href="https://github.com/tox-dev/filelock/commit/f213ea2688d611ab8ec958e591670619b76bbd0d"><code>f213ea2</code></a> ♻️ refactor(api): document lock types and share marker and proxy logic (<a href="https://redirect.github.com/tox-dev/filelock/issues/1122">#1122</a>)</li>
<li><a href="https://github.com/tox-dev/filelock/commit/2a5a9752e6c017b31bf8b3da21fb73e553a77942"><code>2a5a975</code></a> ♻️ refactor: group locks by backend (<a href="https://redirect.github.com/tox-dev/filelock/issues/1121">#1121</a>)</li>
<li><a href="https://github.com/tox-dev/filelock/commit/61470e99233d79609d3e1f8e5836a769bab72ca7"><code>61470e9</code></a> 🧪 test: allow time to acquire a free lock (<a href="https://redirect.github.com/tox-dev/filelock/issues/1120">#1120</a>)</li>
<li><a href="https://github.com/tox-dev/filelock/commit/7c9bc7bdeb726c6a9a8dd0330959dfd112ab1829"><code>7c9bc7b</code></a> 🔒 fix(unix): refuse planted hard links for on_acquired callbacks (<a href="https://redirect.github.com/tox-dev/filelock/issues/1118">#1118</a>)</li>
<li><a href="https://github.com/tox-dev/filelock/commit/59676b695e35686c779f4a7552dd15deb2241d20"><code>59676b6</code></a> 📝 docs: shorten unreleased changelog entries (<a href="https://redirect.github.com/tox-dev/filelock/issues/1119">#1119</a>)</li>
<li><a href="https://github.com/tox-dev/filelock/commit/eb97f6074514146b72c90bdcb0584658a467add9"><code>eb97f60</code></a> 📝 docs: classify the subinterpreter fix as a patch (<a href="https://redirect.github.com/tox-dev/filelock/issues/1117">#1117</a>)</li>
<li><a href="https://github.com/tox-dev/filelock/commit/f7c8403b23e2c348deacfc9d3b826daac3c3eb52"><code>f7c8403</code></a> ⚡ perf(soft-rw): stage HEAD in one directory (<a href="https://redirect.github.com/tox-dev/filelock/issues/1114">#1114</a>)</li>
<li><a href="https://github.com/tox-dev/filelock/commit/b41d59152be18684999511a93904e245875c1e6f"><code>b41d591</code></a> ✨ feat(strict): bound the wait for Windows release (<a href="https://redirect.github.com/tox-dev/filelock/issues/1107">#1107</a>)</li>
<li><a href="https://github.com/tox-dev/filelock/commit/8963c4bb855139a9046170948977afc23f3efe36"><code>8963c4b</code></a> 🐛 fix(async): close without the default executor (<a href="https://redirect.github.com/tox-dev/filelock/issues/1110">#1110</a>)</li>
<li>Additional commits viewable in <a href="https://github.com/tox-dev/filelock/compare/4.2.4...4.3.0">compare view</a></li>
</ul>
</details>
<br />


[![Dependabot compatibility score](https://dependabot-badges.githubapp.com/badges/compatibility_score?dependency-name=filelock&package-manager=uv&previous-version=4.2.4&new-version=4.3.0)](https://docs.github.com/en/github/managing-security-vulnerabilities/about-dependabot-security-updates#about-compatibility-scores)

Dependabot will resolve any conflicts with this PR as long as you don't alter it yourself. You can also trigger a rebase manually by commenting `@dependabot rebase`.

[//]: # (dependabot-automerge-start)
[//]: # (dependabot-automerge-end)

---

<details>
<summary>Dependabot commands and options</summary>
<br />

You can trigger Dependabot actions by commenting on this PR:
- `@dependabot rebase` will rebase this PR
- `@dependabot recreate` will recreate this PR, overwriting any edits that have been made to it
- `@dependabot show <dependency name> ignore conditions` will show all of the ignore conditions of the specified dependency
- `@dependabot ignore this major version` will close this PR and stop Dependabot creating any more for this major version (unless you reopen the PR or upgrade to it yourself)
- `@dependabot ignore this minor version` will close this PR and stop Dependabot creating any more for this minor version (unless you reopen the PR or upgrade to it yourself)
- `@dependabot ignore this dependency` will close this PR and stop Dependabot creating any more for this dependency (unless you reopen the PR or upgrade to it yourself)
You can disable automated security fix PRs for this repo from the [Security Alerts page](https://github.com/sxnlabs/correction-detector-benchmark/network/alerts).

</details>
