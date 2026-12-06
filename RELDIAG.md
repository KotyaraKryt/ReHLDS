# reldiag: diagnostics for "Reliable channel overflowed"

Logging only, game logic is unchanged. Writes `reldiag.log` in the server's working directory:
- on a client's reliable-buffer overflow (the buffer is cleared right after, so this is the last moment to see it);
- when a client's buffer goes above 70% (at most once per 5 s per client).

Each record: client name and slot, map and map time, buffer fill, the write in progress and its source,
and a 10 s breakdown by message name/destination for the client's own buffer and for the shared `reliable_datagram`.
Sources: user messages by name (`ScoreAttrib[one]`), `userinfo`, `signon:*`, `reliable_datagram-merge`, `engine/other`.

Build (use a distro whose glibc is not newer than the server's, e.g. Debian 12):

    apt-get install build-essential gcc-multilib g++-multilib cmake git
    ./build.sh --jobs=8        # result: build/rehlds/engine_i486.so

Changed files: rehlds/engine/common.cpp, common.h, sv_main.cpp, pr_cmds.cpp.
