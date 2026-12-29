# Open Work, Ranked

The repo is on GitHub: **the issues are the source of truth** for everything
open (milestones `1.0.0` and `1.1`, label `later`). This file keeps the
history of what was done and measured, and the decisions below. A mention of
an open point in the history further down is history; the issue holds its
state. The MVP scope is `internals/design.md` section 0.

## Open work (state of 2026-10-21)

Checked against the issues on this date; the issues win if they disagree.

**1.0.0** (milestone `1.0.0`), open: `docs/` #63, book area #64,
release preparation #65. Closed in this
milestone: message texts, `OFTP215`/`OFTP216` split #93, `OFTP219` split (the no-recovery warning is now `OFTP251W`) and `TSTMSG` over all of `src/` #200 (pending merge), `LIST` over 150 transfers #101 (resumes by spool key; PR pending merge), levels 1.4 and 1.3 against a real peer #50 (Oftp4Net, with #190 and #191 found and fixed), books: partner password, VIA and OURID #163 (PR #178, pending merge), `MAXRETRY` cut off mid-file #51 (pending merge of PR #168), receive rules #44, job after receipt #45, partner maintenance
#46, log to SYSOUT #47, `TRACE` #48, `TRACE` follow-ups #86,
spool-thread recovery #49, SVC on TK5 #52, dialog on TK5 #53, no ACEE /
no security product #54, SVC length check #55, session abort while
queued #56, EERP claim #57, file over 750 KB from mendelson #58, daily
`KEEPDAYS` run #59, dialog response time #60, `D P` VIA partner #61,
TN3270 test for Show and Configure #62, libc370 2.24.1 #66, libc370 2.28 and cc370 1.6.3 #197.

**1.1** (milestone `1.1`): user exit after receipt #67, restart #68,
NERPs beyond the relay case #69, buffer compression #70, per-send
overrides #71, `STOP partner` and the three stop strengths #72.

**Later** (label `later`): CMS compression #73, allowed virtual file
names per partner #74, `DISP=COPY` #75, virtual local Odette IDs #76,
routing over several hops #77, RECFM/BLKSIZE through SFIDUSER #78,
exit for the authorization check #79, HTTP API #80, TBCREATE RC 20
from a CLIST #81.

**Never** (decided 2026-10-20, no issue): call windows per partner;
spanned V records over 32752 bytes; a drop file to queue a send while OFTPD
is not running.

## MVP

1. ~~Codec~~ — done (TSTCMD, TSTDATA; RFC 5024 App. A byte for byte).
2. ~~Session engine~~ — done (TSTSESS, ten scenarios over a socket pair).
3. ~~Host driver~~ `host/oftph` — done; interop with mendelson OFTP2 CE at
   level 5 in both directions with EERPs (`internals/interop.md`).
4. ~~KSDS smoke test on MVS~~ — done (`test/mvs/tstksds.c`, JOB02094);
   inserts need a direct PUT (CLAUDE.md).
5. ~~Data set reader/writer~~ — done (`src/mvs/oftp#dsf.c`, TSTDSF on MVS,
   JOB02101): F, V (empty record kept), U (short last block), T (CR-LF split
   across pieces, long line refused with 05), existing target refused 13.
6. ~~OFTPD~~ — runs as a started task on dev1 from `samplib/oftpd`
   (SYS2.PROCLIB/PARMLIB members installed 2026-10-12): files both ways
   with mendelson, EERPs both ways (`internals/interop.md`).
7. ~~OFTP utility~~ — SEND, LIST, SHOW, DELETE, HOLD, RELEASE, RETRY, CALL,
   PARTNERS from TSO and batch (`samplib/oftpbat`, JOB02133/JOB02137).

8. ~~ISPF dialog~~ — OFTPI under ISPF M -> O on dev1: menu, send, transfers
   (S/H/R/T/D), partners (C, S), configure (edit + REFRESH), monitor;
   `test/tso/ispf.lua` drives it over TN3270 (green 2026-10-12). Panels in
   `ispplib/`; dev1 has them in SYSGEN.ISPF.PLIB, OFTP370.DEV.LINKLIB in
   ISPLLIB (SYS1.CMDPROC(ISPF), backup ISPFBAK; ISPMORE backup ISPMOREB).

## Next

- Install and accept docs (`docs/installation.md`, `docs/uninstall.md`,
  `docs/books/guide/ug-install.typ`, `ug-remove.typ`, #210): measured on the
  package that mbt 3.0.1 builds from the 1.0.0 source (`version = "1.0.0"` set
  temporarily), not on the file the CI release run publishes. At the release
  acceptance, run the three jobs against the CI package and compare. The
  captures `ex/ug-install/apply.txt` and `accept.txt` were checked against a
  second first install on that package (2026-11-08) and are identical. Not
  measured: `PURGE=NO` systems, a second run of the allocation job, the accept
  job when `TOFT100` is not applied (`NOTAPPL`) and after a `NOT SEL` apply,
  a system on which `RECEIVE` needs a `VOLUME`, the dummy function on an
  upgraded system that is applied and not accepted. The release is packaged by
  mbt 3.2.1 (#223): its jobs differ from the measured ones in comments and in
  the `COND` of `APPLYCHK` and `APPLY`, which now name `RECV3` too. The guides
  still say that a `RESTORE` works before the accept job, without saying that
  this holds after a first install only.
- Removal docs (`docs/uninstall.md`, `docs/books/guide/ug-remove.typ`, #175):
  the outputs under `docs/books/ex/ug-remove/` come from the locally built
  1.0.0-dev package. Run the jobs again against the 1.0.0 release and replace
  the files. Every later release adds its FMID to the `DELETE` list of the
  dummy function `TOFTDEL`, to the `DEL SYSMOD` and `LIST` statements and to
  the fallback, in both documents.
- ~~Prerelease 0.1.0 on the M38 stands~~ — 2026-10-13: installed through
  SMP from the release assets on m38l, m38x, m38b and m38r
  (`internals/m38-changes.md`), `OFTP004I AUTHORIZED BY SVC` on all four;
  test network steps 1-5 passed over up to four hops, EERP and NERP back
  (`internals/testnet.md`, Results). The first final release is 1.0.0
  (`TOFT100`, deletes `TOFT010`; #65: `mbt.toml` and `CHANGELOG.md` are
  ready, `TOFT100` is not yet checked on any stand, tag and release are
  the maintainer's). `TOFT010` is spent (REC APP ACC on all
  four, `internals/m38-changes.md`; burned in the workspace SMP table
  since 2026-10-19). ~~`LIST CDS/ACDS
  SYSMOD(TOFT020)` on the four stands~~ (TOFT020 and TOFT050 are never spent) -- done 2026-10-19, free on
  all four (m38l JOB01801, m38x JOB00654, m38b JOB02734, m38r JOB00923). ~~Each stand on `main`
  with `SVC=237`~~ -- done 2026-10-19 on all five, a DEV build ahead of
  TOFT010 on the M38 stands, network retest passed
  (`internals/m38-changes.md`).
- **Cross-memory transport** (#1, `internals/xmem.md`, a private SVC):
  SVC 237, free on all five stands (measured 2026-10-14); the ESTAE is
  in (d5b8bdc, measured with a CANCEL on dev1), #2 too; the handlers
  answer through an output function (eeace93); `asm/oftpsvc.asm` is
  written and assembles clean under as370 1.6.3, all 29 field offsets
  holding against `include/oftpsvc.h` under cc370, nothing run on MVS.
  `[module.OFTPSVC]` and `SVC=` (200-255, no default) are in too, so
  mbt assembles and links the routine and `module-data` reports no
  writable data (read the output, not the exit code -- `module-data`
  warns and still exits 0, `internals/xmem.md` section 8).
  **Piece one of the install is on `main`** (PR #11, merged 2026-10-18):
  `src/mvs/oftp#svc.c` with the
  anchor GETMAIN, `__loadhi` and the anchor patch, the SVC
  reserve/restore and the read-back, the new `OFTP_MON` fields, the
  `oftpd.c` wiring and the restore as the first act of
  `oftp_mon_abend()`. It installs and does **not** activate:
  `OFTP_ANC_ACTIVE` stays clear, so a caller gets `OFTP_SVC_DOWN`
  before claiming a slot and there is nothing to leak.
  **Piece two is on `main`** (#16, PR #17, merged 2026-10-18,
  `internals/xmem.md` section 11): the slot thread, the wake ECB, the
  SSCT, the liveness check, the sweep, the client side and
  `test/mvs/tstsvc.c`. Host build and 220/220 host tests clean on
  `main` after the merge, and **nothing has run on MVS** -- which is
  why #16 stays open. Every CSA access is bracketed and lives in
  `oftp#svc.c`; the handlers work on a key-8 copy, so **#15 can only
  let a bracket come off, it can never force one on** -- which is why
  it did not block this. The one place a key-8 read of subpool 241 is
  unavoidable is the client (`oftp#svcc.c`), where nothing can be
  authorized; libc370's `ssct_find()` reads the same CSA chain in its
  caller's key with no MODESET, which is the evidence -- one library's
  source, not a measurement.
  **Both are measured** (2026-10-18, `internals/xmem.md` section 12),
  in a throwaway MVS/CE container and not on a stand: #16 end to end
  18/18 from a STEPLIB that is not APF-authorized, with the SVC entry
  read three times by a second party and agreeing with OFTPD's own
  messages each time; #15 answering **CC 1 for a key-8 access to
  subpool 241** -- fetch legal, store refused -- against a key-8 heap
  control at CC 0. Paging had to be forced to be tested at all
  (`LIST` on a fresh spool is 0 rows); forced, 5 rows came across in
  2 pieces, each exactly once. On TK5 since in a container only
  (#16: `TSTSVC` 34/34; #15's `TSTPROT` not run there), the
  sweep's state table is still unexercised, and the storage-key
  granularity is explicitly NOT settled.
  **#15 is answered** (`test/mvs/tstprot.c`, `tstprot.jcl`):
  `TPROT` against our own `getmain(n, 241)` and `__loadhi()`, with
  ordinary key-8 heap as the control and a scan for a 2K-but-not-4K
  key boundary. It needs **no OFTPD** but it does need an
  **APF-authorized STEPLIB**, because `TPROT` turns out to be a
  privileged instruction (Hercules `control.c`, `PRIV_CHECK` in the
  `E501` handler) -- so the two runs are independent after all, and
  only #16 needs the stand prepared.
  **Measured on m38x 2026-10-18** (`internals/xmem.md` section 10): the
  SVC entry taken and given back, twice -- once through the abend path
  and once through the clean stop -- every reading taken by a second
  party with a BREXX `STORAGE()` job and agreeing byte for byte with
  OFTPD's own `OFTP031I`/`OFTP032I`. OFTPSVC is 1144 bytes, the anchor
  and pool 9536. The first stop abended S0C4 on a key-8 store into the
  key-0 anchor; the ESTAE gave the entry back regardless, because the
  restore is its first act. Fixed, and the fix's prediction held on the
  next run.
  Open from that run: **whether a key-8 read of subpool 241 is legal**
  is assumed, not measured -- **#15**, with `TPROT` as the instrument.
  Piece two does *not* depend on it (every read is bracketed), but the
  client side does, and #15 and the `tstsvc` run need the same stand:
  **one slot request, not two.** The second open point has been withdrawn: "no
  SYSUDUMP appeared" was never observed, only the console log was read
  and a dump goes to SYSOUT (#12 covers the dumps OFTPD leaves on dev1;
  `internals/xmem.md` section 10 says what is and is not known).
  A program check inside the routine gets no recovery of its own: it is
  prevented where it can be -- `TPROT` on both ends of every caller
  range before the claim, so a forged pointer is refused instead of
  faulting in key 0 -- and swept where it cannot
  (`internals/xmem.md` section 6, with the `COPYOUT` state telling a
  faulted copy-out from a caller that is merely swapped out). Both of
  those are in; the sweep itself is part of `oftp#svc.c`, and whoever
  frees a slot owns its in-flight decrement -- a second decrement
  underflows the count and wedges `P OFTPD`. It replaced the TCP
  control port, ~~which goes off by default in 0.2.0~~ removed entirely
  (#32, 2026-10-19). #16 is closed (2026-10-19). The failure cases of
  #1's plan are measured (#34, `internals/xmem.md` section 15, MVS/CE
  containers): a second `S OFTPD`, `P OFTPD` with clients parked, a
  client cancelled while parked, a full pool, the sweep. Open from
  there: a batch caller cancelled while parked holds its slot for 300 s
  (four in five minutes fill the pool) -- **#36**: told apart by the
  job's CSCB and its JES job id now (`internals/xmem.md` section 16),
  a resubmitted job of the same name included; ~~a caller woken by the stop is told "not reached"~~ -- it is
  told `OFTPD stopped before carrying out the request` now, and an
  answer given after the stop cleared ACTIVE is delivered instead of
  being discarded (section 15); ~~TK5, a cancelled TSO user and the
  `TPROT`/`MVCK` race are not measured~~ -- measured in a TK5 container
  (#52, section 17): a cancelled TSO user's slot is freed when the slot
  thread reaches it (`OFTP064W`/`OFTP066W`), not at the cancel, and the
  pool is whole; a reply buffer freed during the park takes the answer
  without a program check (`TSTSVCR`). Open: a new TSO logon reusing the
  same ASID and ASCB address before the slot thread reaches the slot,
  the program-check outcome of the copy-out, and the request-side window
  between `TPROT` and `MVCK` (analysed, not shown).
  **The utilities use it** (#22, `internals/xmem.md` section 13): no
  host means the SVC, no fallback to TCP; the caller's userid travels
  beside the request line, and `ADMIN=` in `OFTPPRM` decides who sees
  and changes every transfer (everyone else: only their own). Measured
  in two throwaway containers: `OFTP` batch from a library that is not
  APF-authorized, two owners with and without `ADMIN=`, paging through
  the client, the dialog on a 43-row screen. Then in a TK5 container
  (2026-10-18): OFTPD authorized through SVC 244 from a library not in
  `IEAAPF00`, SVC 237 taken and given back (read by a second party),
  two RAKF userids (HERC01 in `ADMIN=`, HERC02 not), paging, `TSTSVC`
  34/34; then on the stand m38b as a test instance beside its OFTPD
  (`TSTSVC` 20/20, SVC 237 back to `00017068` at the end). Open from it:
  - ~~The dialog has not run on TK5 at all~~ (#53): it runs there with the
    panels unchanged, see `docs/installation.md` section 9. Measured in a
    TK5 container (2026-10-20): menu, send, the transfer list with S, H,
    R, T and D, the partner list with C and the pick for send, configure
    (Revedit, then the partner member is read again), monitor, and
    `test/tso/ispf.lua`. Not measured: a wide screen other than 132x43,
    and any ISPF but TK5's.
  - ~~**`SEND` reads the data set with OFTPD's authority**~~: over the
    SVC the caller's READ is checked at queue time (RACINIT PASSCHK=NO,
    RACHECK), measured in a TK5 container with a deny profile
    (`internals/xmem.md` section 14). A caller without an ACEE and a
    system without a security product: `TSTSEC`, section 19 (#54).
  - ~~A request over 255 bytes is refused by the client before the SVC
    (`TSTSVC` step 2b); the routine's own length check is exercised by
    no test~~ (#55): `TSTSVC` step 2c issues the SVC directly with
    declared lengths of 256 and up, zero and negative. Measured in an
    MVS/CE container: 30/30; with the check disabled it fails (28/30).
  - The dialog's profile on dev1 still holds `127.0.0.1`: clear the host
    under option 5 when the SVC is on there.
- ~~Before 0.2.0: the spool after an abend~~ (#2) -- OFTPD runs VERIFY
  itself when the open fails (rc 4 after a CANCEL, measured on dev1) and
  says so in `OFTP021W`.
- ~~Before 0.2.0: a session subtask that abends~~ -- libc370's subtask
  driver runs it with no recovery, so the session stayed counted, its
  partner was refused (ESID 03), its spool record stayed ACTIVE and
  `P OFTPD` hung (dev1, 2026-10-15). The session now runs under `try()`
  and is cleaned up like one that ends (`OFTP209E`, `OFTP203I`); measured
  on dev1 with a debug-only trigger (`-DOFTP_DEBUG_ABEND`). The engine's
  record buffer is freed after an abend too (it kept about 38 KB per
  abend, measured on dev1 2026-10-18), and the spool's lock is given back
  (hardening: the session holds it for a few pointer stores, an abend
  there needs a damaged spool block).
- ~~A session aborted while its spool request is queued~~ (#56) -- that can
  only happen when the thread that attached the session ends at stop with
  the session still running (it used to give up after 60 s). Measured in
  a container with a debug-only spool stall: `try()` does **not** recover
  there. The S0A03 runs it as cleanup only (retry suppressed), so none of
  `session_thread`'s cleanup runs, the step is abended, the queued request
  is left on a dead stack and the spool thread dies POSTing it (S202); the
  sched thread's next spool request then waits for good and `P OFTPD`
  never ends. The attaching threads no longer give up: they wait for the
  sessions and say `OFTP096W` every minute. With the spool stalled for
  80 s and 150 s across a `P OFTPD` the session ended normally and
  `P OFTPD` completed; a wedged session is ended by CANCEL.
- ~~The spool thread runs without recovery~~ (#49): an abend in `serve()`
  ended the thread, and every spool request after that waited for good,
  `P OFTPD` included. `serve()` runs under `try()` now; the request gets
  `OFTP_SPL_ERROR` (`OFTP219E` on the console) and the thread goes on.
  Measured in a container with `-DOFTP_DEBUG_ABEND`: without the fix
  TSTSPL hangs (cancelled after 49 s, S222); with it 51 abends were each
  answered, each followed by a good request, the close completed, and the
  region's free storage was 3,766,184 bytes after the first abend and
  after the 51st. Not measured: an abend inside VSAM's own code (the
  trigger is in `serve()` before any VSAM call), and the stop of a
  running OFTPD (the close is the same call).
- ~~Every OFTPD end writes a SYSUDUMP~~ (#12): `S30A` in VSAM's CLOSE
  (SVC 20 issuing SVC 10), because the spool thread closed a cluster the
  main task had opened. The main task closes it now. In an MVS/CE
  container: before, a 13 971-line dump at the stop; after, none in four
  ends, and transfers kept across a restart with no `OFTP021W`.
- ~~Session subtasks are never detached~~ (#3) -- each kept about 69 KB
  until a restart (50 sessions on dev1, 7536 KB to 4096 KB largest free
  block). The listener and the scheduler now free each subtask once it
  has ended and wait for the rest at stop; flat over 50 sessions, and
  `D M` shows the largest free block and the subtask handles.
- An EERP held at a relay after a call collision (testnet.md, Results),
  **#18**: reproduced between dev1 and m38b on 2026-10-18. Both sides
  mark the partner busy before the call, refuse each other (ESID 03,
  `OFTP202W`), wait RETRY from the same second and collide again until
  timing jitter lets one call through. ~~ESID 08 and a random 5-60 s
  pause after a refused call~~ -- PR #19: in two MVS/CE containers five
  full collisions out of seven trials, each resolved by one call after
  the shorter pause, both files and EERPs delivered after 17-46 s
  (`internals/design.md` 6.1). ~~`SESSIONS=n` per partner, default 1,
  files and EERPs claimed by one session~~ -- PR #20: 20 files over two
  parallel sessions and 12 each way at once, each sent, received and
  confirmed once; with `SESSIONS=1` the collision resolves as before.
  `MAXSESS` reached keeps the silent close. A session ending while it
  holds an EERP claim: measured (#57, `internals/design.md` 6.1); claims
  of other kinds are not.
- ~~A file over about 750 KB between two OFTPDs ends EFNA 12~~ (#21):
  the SFID now carries the tracks used at the volume's track length, and
  a size of 0 gets `TRK(15,15)` instead of `TRK(5,3)`. Measured in two
  MVS/CE containers: 64 000 records (5 MB) delivered with the EERP and
  identical; `TSTDSF` 40/40. A file from mendelson over 750 KB: U and T
  arrived identical, F failed with EFNA 05 because mendelson sets the
  end-of-record flags wrongly at buffer ends -- fixed in #58 (F records
  are cut at the LRECL), 5 MB identical with the EERP back both ways
  (`internals/interop.md`). V from mendelson is not measured.
- ~~The control port answers one of several requests that arrive at
  once~~ -- moot, the port is gone (#32).
- ~~`F OFTPD,D P`: name the `VIA` partner instead of `-:3305`~~ -- `VIA name` (#61).
- ~~mendelson: the M38 nodes as partners there~~ — 2026-10-14, with
  the rename DEV1 -> `O0000000000DEV1`, MENDEL -> MAC1
  (`O0000000000MAC1`): M38R -> MAC1 and MAC1 -> M38R (DEV1 as
  mendelson's gateway) both delivered with the EERP back
  (`internals/testnet.md`, "Renamed").
- ~~dev1 on the new names~~ — 2026-10-13 (STC00661, `OFTP004I
  AUTHORIZED BY SVC`, ISPF test green, `OFTP370.DEV.LINKLIB` scratched;
  `internals/dev1-changes.md`).
- ~~Retry limit (`MAXRETRY`, design 3.3)~~ — measured on dev1 2026-10-13
  and, for a transfer cut off mid-file and the wait after a call that
  failed before any file, in a container 2026-10-21 (#51,
  `internals/interop.md`). Still untried: a NERP for a level 1.3 sender
  (#50) and a cut of the second file in a session whose first file went (#171).
- Dialog: `S` (show) and Configure are driven by the TN3270 test (#62,
  TK5 container 2026-10-20), as is the partner maintenance. Panels for 80x43, measured on dev1 2026-10-13 at 80x43 and 160x62
  (s3270 `-model 3279-4-E`, `-model 3279-5-E -oversize 160x62`): on
  Wally's ISPF `EXPAND(//)` works on TBDISPL panels, inside the ZCMD
  field and in `)MODEL` lines (`@Z / /+` lets the last field grow); a
  two-line model works. A model line without it ends at column 80 of the
  source; a field after `/ /` keeps its literal length, so pad it and end
  it with an attribute; `&VAR` in text is substituted before expanding
  and swallows the blank after it. Menu and Send need more than 24 rows;
  `test/tso/ispf.lua` runs at 80x43 (`[tso.ispf] size`, mbt 3.0.0-dev).
- TBCREATE from a CLIST (#81) answers RC 20 on dev1 (also with the variables
  set first, as Wally's CMEMFIND does); not understood.
- ~~Dialog lag over the control port~~ (1.1-1.2 s per request, suspects
  connect() and closesocket() through DYN75) -- moot, the port is gone
  (#32). How long a dialog request takes over the SVC is not measured.

- ~~Spool housekeeping~~ (from The Other's cleanup job): `KEEPDAYS=n`
  (default 7) deletes finished transfers once a day, `PURGE [DAYS(n)]`
  and `F OFTPD,PURGE [n]` on request (design 3.3.1). Measured in two
  MVS/CE containers and `TSTSPL` 27/27; the daily run itself deleting
  transfers really older than `KEEPDAYS` is observed too (#59,
  2026-10-20, `TSTKEEP`, design 3.3.1). Later: purge by partner or name,
  a spool backup job.
- ~~HOLD/RELEASE per partner~~ (The Other `H-ALL`/`S-sid`): `HOLD|RELEASE
  PARTNER(name|*) [VFN(prefix*)]` from the utility (what the caller may
  change) and `F OFTPD,HOLD|RELEASE name|ALL`; the changes and the
  single-key HOLD/RELEASE/RETRY are conditional puts now
  (`oftp_spl_putif()`). Measured in an MVS/CE container, `TSTSPL` 33/33.
  Still open from design 8 (#72): `STOP partner`, the three stop
  strengths, and the other's `C-sid` (cancel the running transfer into HELD).
  The session's own claim (`claim_out`) is still a plain get and put.
- ~~Delete after EERP~~ (the other's `DISP=DELETE`): `SEND ... DISP(DELETE)`,
  over the SVC, ALTER checked at queue time, the data set deleted when the
  EERP arrives (design 3.2). Measured between two MVS/CE containers; the
  NERP case (source kept) and an ALTER refusal are read, not run. Later:
  `DISP=COPY`, and the other's rename of the source at queue time.
- ~~Earliest start and a sending window~~ (the other's `STRTDATE`/`STRTTIME`/
  `SENDWIN`): measured between two MVS/CE containers (a send due at 17:03
  was called at 17:03:02, not before); `TSTSCH` 32/32. libc370#392
  (`mktime()` ignores the zone) is worked around. Later from The Other: a
  deadline (`ENDDATE`/`ENDTIME`) and `ERRJOB`.
- ~~Receive rules, names and REPLACE~~ (#44, `internals/receive-rules.md`
  sections 6 and 7): member `OFTPRCV0`, first match wins, `DSN=` symbols,
  `REPLACE=Y` by renaming the old data set aside, unit/volume/space/XLATE;
  measured between two OFTPDs in a container (`TSTRCVM`). Open from it:
  ~~the job after receipt~~ (#45, `JOB=`, section 8 of the same file; not
  built: `?QDATE ?QTIME` and the rest of The Other's date symbols, a job after a
  send, `ERRJOB=`; open: libc370's `rread()` cannot tell a read error from
  the end of the member, so the record count of the second pass catches
  only a read that fails differently from the first), `TO=` forwarding, GDG, SYSOUT, tape; security review fixes (first qualifier fixed, `%CTR`,
  PS-only `REPLACE=Y`, restore of the backup at start); not measured on MVS:
  a receive failing midway with `REPLACE=Y`, `XLATE=`, `SPACE=` with no size
  in the SFID.
- ~~Log to a SYSOUT data set instead of every line by WTO; a log-only
  message class (design 8)~~ -- #47: `DD OFTPLOG`, class `P`,
  the message appendix of the Reference. Not done: a log viewer, log switching, size limits.
- ~~`docs/`: a configuration guide beside `docs/installation.md`~~ -- in the
  books (#63).
- ~~Partner maintenance by command and ISPF~~ (#46): `PARTNER
  ADD|CHANGE|DELETE|SHOW` over the SVC, `OFTP PARTNER ...`, the dialog's
  partner list and entry panels; the partners kept by command are P
  records in the spool and win over `OFTPPTN` by name, `REFRESH` reads
  `OFTPPTN` only (design 4). A partner with transfers in the spool is
  never deleted. Measured (container, 2026-10-20, after the review
  fixes; after the security review A is 60/60 and `TSTSPL` 64/64, the
  rest unchanged): `TSTPTM` A 29/29, P1 10/10, P2 4/4, B 13/13, C 8/8 (two
  OFTPDs: add, change, send, refused delete, OFTPPTN partners, REFRESH,
  restart, delete, non-admin refusals), `TSTPTN`, `TSTSPL`; the trace of
  a deleted partner is gone from the slot a new one takes (by hand,
  console). The ISPF panels and `OFTPI`:
  `test/tso/ispf.lua` drives new (blank and taken Odette ID, a name that
  exists), M, X, E, an unknown line command, D (refused 513 and 512,
  then done) over TN3270 (TK5 container, 2026-10-20). Not measured: the
  dialog as a user without ADMIN=.
  Review follow-up (#113, container, 2026-10-20): `DELETE` and `REFRESH`
  walk the spool outside the monitor lock (they held it 4 to 9 s at 3000
  records, about 1.4 to 2.4 ms a record); a session set-up during a
  `DELETE` walk waited 6.1 s before, 80 ms (the idle figure) after.
  `TSTPTM` A 61/61, P1/P2/B/C unchanged, `TSTTAKE` 9/9.
  ~~`PASSWORD` empty means an open partner~~ (#129): still allowed;
  `PARTNER ADD`/`CHANGE` of an enabled partner that ends up without a
  `PASSWORD` answers `210` plus a `100 WARNING` row (batch RC 4). A
  partner from `OFTPPTN` without `PASSWORD` is open the same way and
  gets no warning (the member is not a command).
  Review follow-up (#136): the warning says so when the partner has an
  `ADDRESS` (the peer must still call from it); an answer the client
  reads as incomplete no longer leaves the code of its last line in
  `*code`. Still open: an `OFTPPTN` partner without `PASSWORD` gets
  neither message nor refusal at load (needs a decision).
  ~~`PARTNER SHOW` shows ADDRESS and OURID to every user~~ (#129): for
  a caller without `ADMIN=` both print `-`, the line keeps its shape.
  Measured (container, 2026-10-21): `TSTPTM` A 69/69, P1 11/11, P2 4/4,
  B 13/13, C 10/10; before the change A 66/69 and C 8/10 (the new
  checks). The ISPF partner editor takes any `2xx` as done (it read RC 0 only,
  so a `210` left it in the entry panel); changed by reading; the
  script above has no check for the `210` case.
- Books ML09-0001 (User's Guide) and ML09-0002 (Reference): ~~skeleton
  and CI~~ -- #64 (`docs/books`, `books.yml`); ~~chapters, the message
  reference with its check~~ -- #63, for the state of `main`, partner
  maintenance and receive rules included; ~~partner password, `VIA`,
  `OURID` default, entry panel~~ -- #163 (PR #178). ~~Whether `docs/messages.md`
  goes~~ -- it went; the books replace it, and `tools/check-messages.py`
  checks `docs/books/ref/msg-*.typ`.
- Books by tasks (#180, MVS-288): the Guide is organised by what a user or an
  operator does, with sessions from a run on a throwaway TK5 container
  (`docs/books/ex/ug-*`); protocol and record tables are in the Reference
  (`ref/ref-proto.typ`). The captures show the version `1.0.0-dev (b45dbac)`:
  run them again against the 1.0.0 release. Not shown for want of a run: APF
  and IPL, a PC peer, a refused log-on.
- ~~Read the Docs project and PDFs on the release~~ (#188): the site is
  `mvslovers.readthedocs.io/projects/oftpd/`, and `release.yml` has a `books` job
  that attaches `ml09-0001-*.pdf`, `ml09-0002-*.pdf` and their `SHA256SUMS`
  lines. Open: the bookmaster register row ("attached to releases from
  v1.0.0"), and the Draft paragraph of the edition notices at release.
- ~~GitHub repository, CI~~ — `mvslovers/oftpd` (2026-10-13).

- ~~#13: about 520 bytes per session abend~~ -- libc370's `try()`
  retried without `SDWAFREE` and nobody freed the SDWA (the 6 KB of
  dev1 were the largest-block probe, not a loss). Fixed in libc370
  2.23.0 (mvslovers/libc370#640); measured again in a
  container 2026-10-19: 50 abends and 50 normal sessions, the region's
  free storage the same to the byte. The `OFTP103I`/`D MH` instrument
  is gone with it.
- ~~#66: raise the libc370 floor~~ -- now **2.24.1** (cc370 stays 1.6.1).
  Measured in a container 2026-10-20: host tests 363/363, `TSTSPL` 33/33,
  an inbound and an outbound transfer byte for byte, `module-data` with
  the same output as on 2.23.0. `TSTSCH` fails 8 of 32 assertions on
  MVS/CE with 2.23.0 and with 2.24.1 alike, so the bump did not cause it
  (the test reads the zone through `localtime_r()`); not yet understood.
- ~~#197: toolchain for the 1.0.0 acceptance~~ -- floor now libc370 **2.28**
  and cc370 **1.6.3**. Measured in a container 2026-11-06: host tests
  915/915, `mbt test --mvs` 1342/1342 (batch and TSO), `TSTKSDS` 18/18,
  `TSTSPL` 64/64, `module-data` with no `writable data in` line for the
  product modules (only the test modules, as before). `TSTSCH`, which
  failed 8 of 32 on 2.23.0 and 2.24.1, passes on 2.28. `TSTRCV` read a
  host file on MVS since #150; that part is host only now.
- ~~#60: how long a request takes over the SVC~~ -- measured in a
  container 2026-10-20 (`internals/xmem.md` section 18): `STATUS`,
  `SHOW`, `DELETE` 1-5 ms idle and under 100 ms loaded, `SEND` 27-143 ms
  by spool size, `LIST` over a second from about 150 transfers idle and
  from 50 loaded. Cause (every piece scans the whole spool again) and
  the fix are #101 (fixed, `internals/xmem.md` section 20); a batch OFTPD
  needs `TIME=1440` (sample updated).
- ~~#101: `LIST` is quadratic in the number of transfers~~ -- resumes by
  the spool key of the last row; idle 200 rows 2.2 s -> 0.35 s, flat per
  row (`internals/xmem.md` section 20). Loaded it can still pass a second
  at 100 rows and more (one SVC round trip per piece).

## After the MVP

Everything that was listed here is an issue now; see "Open work" above.

## Maintainer decisions

- ~~Product name~~ — OFTPD, repo `oftpd` (2026-10-13).
- ~~FMID prefix `TOFT`~~ -- in use (`TOFT010` spent). The first final
  release is `TOFT100`, not `TOFT020`; `TOFT020` and `TOFT050` were never
  spent (#65). ~~Book area~~ (ML09, approved); the rows in the root
  `CLAUDE.md` are the maintainer's.
