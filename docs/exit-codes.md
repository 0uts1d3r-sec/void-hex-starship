# Exit codes in hexadecimal

Every command ends with an exit code, a number from 0 to 255. The prompt shows it in hexadecimal.

0 means success. Anything else means something went wrong.

Apart from a few conventions (0, 126, 127 and 128 + signal), each program picks its own codes. The same number can mean different things depending on the command. When in doubt, check the `EXIT STATUS` section of its man page.

## Reading hex

| Notation | Meaning |
|---|---|
| `0x` | The number that follows is hexadecimal (base 16) |
| `0x01` and `0x1` | Same value. The leading zero is only padding |
| `0x0A` | 10 |
| `0x7F` | 127 (7 × 16 + 15) |
| `0xFF` | 255, the maximum |

Converting in the shell:

```bash
printf '%d\n' 0x7F
printf '0x%02X\n' 127
```

## Common codes

| Hex | Dec | Name | Meaning |
|---|---|---|---|
| `0x00` | 0 | Success | The command worked |
| `0x01` | 1 | General error | The command failed, no further detail |
| `0x02` | 2 | Misuse | Invalid option, missing file for some tools (`ls`, `grep`), shell syntax error |
| `0x7E` | 126 | Not executable | The command exists but cannot be run (missing `x` permission, not a program) |
| `0x7F` | 127 | Command not found | Typo, program not installed, wrong `PATH` |
| `0x81`-`0x9F` | 129-159 | Killed by a signal | 128 + signal number, see below |
| `0xFF` | 255 | Out of range | Often an `ssh` connection error, or `exit -1` |

A value above 255 wraps around: `exit 256` gives `0x00`, `exit 257` gives `0x01`.

## sysexits.h codes (64-78)

Mail-related programs (`sendmail`, `postfix`) follow the BSD `sysexits.h` convention. You will rarely see them elsewhere.

| Hex | Dec | Name | Meaning |
|---|---|---|---|
| `0x40` | 64 | `EX_USAGE` | Wrong command line usage |
| `0x41` | 65 | `EX_DATAERR` | Bad input data |
| `0x42` | 66 | `EX_NOINPUT` | Input file missing or unreadable |
| `0x43` | 67 | `EX_NOUSER` | Unknown user |
| `0x44` | 68 | `EX_NOHOST` | Unknown host |
| `0x45` | 69 | `EX_UNAVAILABLE` | Service unavailable |
| `0x46` | 70 | `EX_SOFTWARE` | Internal software error |
| `0x47` | 71 | `EX_OSERR` | Operating system error |
| `0x48` | 72 | `EX_OSFILE` | System file missing or unreadable |
| `0x49` | 73 | `EX_CANTCREAT` | Cannot create output file |
| `0x4A` | 74 | `EX_IOERR` | Read or write error |
| `0x4B` | 75 | `EX_TEMPFAIL` | Temporary failure, try again later |
| `0x4C` | 76 | `EX_PROTOCOL` | Protocol error with a remote server |
| `0x4D` | 77 | `EX_NOPERM` | Permission denied |
| `0x4E` | 78 | `EX_CONFIG` | Configuration error |

Codes 3-63 and 79-125 have no shared meaning. Programs use them freely.

## Signals (0x81 to 0x9F)

When a program is stopped by a signal, the shell reports 128 + the signal number. In hex that is `0x80` plus the number.

Most useful ones:

| Hex | Dec | Signal | Usual cause |
|---|---|---|---|
| `0x81` | 129 | `SIGHUP` | Terminal closed while the program was running |
| `0x82` | 130 | `SIGINT` | Ctrl+C |
| `0x83` | 131 | `SIGQUIT` | Ctrl+\ |
| `0x86` | 134 | `SIGABRT` | The program aborted itself after a serious error |
| `0x89` | 137 | `SIGKILL` | `kill -9`, or the kernel OOM killer. Cannot be caught |
| `0x8B` | 139 | `SIGSEGV` | Segmentation fault |
| `0x8D` | 141 | `SIGPIPE` | Wrote to a closed pipe (`cmd \| head`). Usually harmless |
| `0x8F` | 143 | `SIGTERM` | Polite termination request (`kill`, system shutdown) |
| `0x94` | 148 | `SIGTSTP` | Ctrl+Z |

Full list (Linux x86 and x86-64 numbering):

| Hex | Signal | Hex | Signal | Hex | Signal | Hex | Signal |
|---|---|---|---|---|---|---|---|
| `0x81` | HUP | `0x89` | KILL | `0x91` | CHLD | `0x99` | XFSZ |
| `0x82` | INT | `0x8A` | USR1 | `0x92` | CONT | `0x9A` | VTALRM |
| `0x83` | QUIT | `0x8B` | SEGV | `0x93` | STOP | `0x9B` | PROF |
| `0x84` | ILL | `0x8C` | USR2 | `0x94` | TSTP | `0x9C` | WINCH |
| `0x85` | TRAP | `0x8D` | PIPE | `0x95` | TTIN | `0x9D` | IO |
| `0x86` | ABRT | `0x8E` | ALRM | `0x96` | TTOU | `0x9E` | PWR |
| `0x87` | BUS | `0x8F` | TERM | `0x97` | URG | `0x9F` | SYS |
| `0x88` | FPE | `0x90` | STKFLT | `0x98` | XCPU | | |

Some signals (`CHLD`, `CONT`, `URG`, `WINCH`) do not terminate a program by default, so you will almost never see their codes.

Ctrl+C caveat: a program that catches `SIGINT` itself (`nuclei`, for example, does a graceful shutdown) exits with its own code, often `0x01`, instead of `0x82`. The prompt shows the real exit code of the program, not the signal.

## Tool-specific codes

| Tool | Code | Meaning |
|---|---|---|
| `grep` | `0x00` | At least one match |
| `grep` | `0x01` | No match (not a failure) |
| `grep` | `0x02` | Real error (missing file, bad regex) |
| `diff` | `0x00` / `0x01` / `0x02` | Identical / different / error |
| `curl` | `0x06` | Could not resolve host |
| `curl` | `0x07` | Failed to connect |
| `curl` | `0x16` | HTTP error (with `-f`) |
| `curl` | `0x1C` | Operation timed out |
| `curl` | `0x23` | SSL/TLS connection error |
| `curl` | `0x3C` | SSL certificate problem |
| `ssh` | `0xFF` | Connection or authentication error |
| `timeout` | `0x7C` | The command exceeded the time limit |
| `make` | `0x02` | Error during the build |
| `git` | `0x80` | Fatal error |
| `python` | `0x01` | Unhandled exception |
| `python` | `0x02` | Bad command line arguments |
| `systemctl is-active` | `0x03` | Service is not active |

The screenshot in the README shows one of these: `curl -f` on a 404 page exits with `0x16` (22).

## Trying them

```bash
true                     # 0x00
false                    # 0x01
ls /nonexistent          # 0x02
./file-without-x         # 0x7E
commandthatdoesnotexist  # 0x7F
bash -c 'exit 42'        # 0x2A
sleep 30                 # Ctrl+C gives 0x82
```

To read the code of the last command without the prompt: `echo $?`.
