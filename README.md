# void-hex

A Starship prompt theme that shows the exit code of the last command in hexadecimal.

Created by **outs1d3r**.

![screenshot](screenshots/screenshot.png)

![screenshot 2](screenshots/screenshot-2.png)

The prompt is two lines: path, git and language info on the first, the exit code on the second.

```
~/Pentest/htb
0x00 nmap -sV 10.10.11.5
```

- `0x00` in the default text color means the last command succeeded.
- Any other code is printed in red (`0x01`, `0x7F`, `0x82`...).
- Language badges use the official GitHub Linguist colors.
- Everything else uses ANSI color names, so the prompt follows your terminal theme.
- While a VPN is up, the IP of `tun0` is shown in front of the path. If `$TARGET` is set, it is shown too.

## Files

| File | Description |
|---|---|
| `starship.toml` | The theme (bash, zsh, fish, tcsh) |
| `starship-status.toml` | Same theme for elvish, nushell, PowerShell, ion, xonsh |
| `docs/exit-codes.md` | What each exit code means |

## Requirements

- [Starship](https://starship.rs)
- A [Nerd Font](https://www.nerdfonts.com/) for the directory lock and duration icons

## Install

```bash
cp starship.toml ~/.config/starship.toml
```

Add this line at the end of your `~/.bashrc`, after the Starship init:

```bash
export STARSHIP_CMD_STATUS
```

Some Starship versions (1.27.0 for example) set `STARSHIP_CMD_STATUS` without exporting it, so the custom modules cannot read it. Without the line above the exit code will not appear. Newer versions export it themselves and the line does nothing.

Open a new terminal to apply the changes.

## Shell support

The exit code in `starship.toml` is printed by two `custom` modules that read `STARSHIP_CMD_STATUS`. Whether that variable reaches them depends on the shell. Checked against the init scripts of Starship 1.27.0:

| Shell | Config | Status |
|---|---|---|
| bash | `starship.toml` | Works with `export STARSHIP_CMD_STATUS` in `~/.bashrc` (tested) |
| zsh | `starship.toml` | Same line in `~/.zshrc` (not tested) |
| fish | `starship.toml` | `set -gx STARSHIP_CMD_STATUS 0` in `config.fish` (not tested) |
| tcsh | `starship.toml` | `setenv STARSHIP_CMD_STATUS 0` in `.tcshrc` (not tested) |
| elvish, nushell, PowerShell, ion, xonsh | `starship-status.toml` | Does not need the variable (not tested) |

### starship-status.toml

For shells that do not provide `STARSHIP_CMD_STATUS`, use `starship-status.toml` instead:

```bash
cp starship-status.toml ~/.config/starship.toml
```

It uses Starship's built-in `status` module, which receives the code directly from the shell init (`--status=`), so nothing needs to be exported. The init scripts of elvish, nushell, PowerShell, ion and xonsh all pass it.

Differences from `starship.toml`:

- The code is printed as `0x1` instead of `0x01`.
- The VPN IP still needs `/sys/class/net/tun0` and `ip`, so it only shows on Linux. On Windows with PowerShell it simply will not appear. You can delete the `[custom.vpn]` section and the `${custom.vpn}\` line in `format`.
- The `◂` vi mode indicator is not available in every shell.

Works with any shell, including bash and zsh, if you prefer not to add the export line.

### custom vs status

| | `starship.toml` (`custom`) | `starship-status.toml` (`status`) |
|---|---|---|
| Where the code comes from | Environment variable `STARSHIP_CMD_STATUS` | Passed directly by Starship (`--status`) |
| Setup | `export STARSHIP_CMD_STATUS` needed on some versions | Nothing to export |
| Cost | Runs `sh` on every prompt | No extra process |
| Zero padding | `0x01` | `0x1` |
| Pipes and signal names | No | Yes, with `pipestatus` and `map_symbol` |
| Other info (VPN IP, anything) | Any shell command | Only what the module provides |
| Failure mode | Prints nothing if the variable is missing | None |

Use `starship.toml` if you want the two-digit code and use bash, zsh, fish or tcsh. Use `starship-status.toml` for any other shell, or if you want the simplest setup.

## VPN and target

The IP of your `tun0` interface is shown only while a VPN is up (HackTheBox, TryHackMe, etc.). It reads `/sys/class/net/tun0` and runs `ip`, so this part is Linux only. With WireGuard, replace `tun0` with `wg0` in the file.

The content of `$TARGET` is shown in red:

```bash
export TARGET=10.10.11.5
unset TARGET
```

Helper functions for your `.bashrc`:

```bash
target()   { export TARGET="$1"; }
untarget() { unset TARGET; }
```

Result:

```
tun0 10.10.14.7 → 10.10.11.5 ~/Pentest/htb
0x00 nmap -sV $TARGET
```

## Try it

```bash
true                    # 0x00
false                   # 0x01
ls /nonexistent         # 0x02
commandthatdoesnotexist # 0x7F
bash -c 'exit 42'       # 0x2A
sleep 30                # Ctrl+C gives 0x82
```

More codes and their meaning in [docs/exit-codes.md](docs/exit-codes.md).

## Examples

| Command | Result |
|---|---|
| `true` | ![](screenshots/screenshot-3.png) |
| `false` | ![](screenshots/screenshot-4.png) |
| `commandthatdoesnotexist` | ![](screenshots/screenshot-5.png) |
| `bash -c 'exit 42'` | ![](screenshots/screenshot-6.png) |
| `sleep 30`, then Ctrl+C | ![](screenshots/screenshot-7.png) |
| `export TARGET=10.10.11.5` | ![](screenshots/screenshot-8.png) |
| Creating a `tun0` interface | ![](screenshots/screenshot-9.png) |

## Notes

- Tested with Starship 1.27.0 and bash on Arch Linux.
- The exit code is printed on two digits (`0x01`, not `0x1`).
- In vi mode the prompt shows `◂`. This works in zsh; in bash the keymap is not passed to Starship.

## License

MIT, see [LICENSE](LICENSE).

## Author

outs1d3r
