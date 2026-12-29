# rsync.yazi

A [yazi](https://yazi-rs.github.io/) plugin for copying files to your other machines with rsync.

Select files, press a key, pick a machine, type a folder — with a live progress bar in the status line.

## Requirements

- yazi 26.9 or newer
- rsync (3.2.3+ recommended, for `--mkpath`)
- passwordless SSH authentication to each machine

## Installation

```sh
ya pkg add shaakz/rsync
```

Add a binding to `~/.config/yazi/keymap.toml` — make sure it isn't already in use:

```toml
[[mgr.prepend_keymap]]
on   = [ "R" ]
run  = "plugin rsync"
desc = "Rsync selection to a machine"
```

## Usage

Select some files (or just hover one) and press the key:

1. Pick a machine from the menu at the bottom.
2. Type a folder. It's always relative to the home directory on that machine, so
   `datasets/` means `~/datasets/`. Leave it empty for `~` itself.

The selection is placed **inside** that folder, which is created if it doesn't
exist. A selected folder keeps its name: `photos` sent to `datasets/` ends up in
`~/datasets/photos/`.

`<Esc>` cancels at either step.

While the transfer runs, a bar appears on the right of the status line:

```
 rsync ████░░░░░░  47% 9.49MB/s 1/3
```

It shows the overall percentage, rate, and files completed, and disappears when
the transfer ends. Quitting yazi mid-transfer cancels it — `--partial` is on, so
re-running resumes rather than starting over.

## Configuration

Set up your machines in `~/.config/yazi/init.lua`:

```lua
require("rsync"):setup {
	hosts = {
		{ on = "s", host = "server" },
		{ on = "n", host = "user@192.168.1.20", desc = "nas" },
	},
}
```

Each one needs a key (`on`) and a `host`: a `Host` from `~/.ssh/config`, or
`user@address`. `desc` is an optional label. Keys must be unique. Restart yazi
after editing — `init.lua` is only read at startup.

### Options

| Option | Default | Meaning |
| --- | --- | --- |
| `hosts` | `{}` | Machine menu entries |
| `mkpath` | `true` | Create the destination folder if it doesn't exist |
| `bar_width` | `10` | Width of the progress bar, in cells |
| `status_order` | `1500` | Where the bar sits among the status line's right-hand items |
| `extra_args` | `{}` | Extra rsync flags, e.g. `{ "--exclude=.DS_Store" }` |

`mkpath` needs rsync 3.2.3+ on both ends. If the far end is older, the plugin
notices and retries without it rather than failing.

## Troubleshooting

Logs are written to `~/.local/state/yazi/yazi.log`.

## Credits

A fork of [GianniBYoung/rsync.yazi](https://github.com/GianniBYoung/rsync.yazi)
by [Gianni B. Young](https://github.com/GianniBYoung), which this builds on.
Original demo art by [chrissabug](https://x.com/chrissabug).

This fork adds the status-line progress bar and the machine menu, and
changes the destination to always be a folder in the remote home directory.

## License

See [LICENSE](LICENSE).
