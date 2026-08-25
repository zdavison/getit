# getit

Download a file from a URL with whatever the machine already has.

`getit` is one POSIX `sh` script. It tries each download method in turn and
stops at the first that works. Use it when you land in a minimal container and
`curl` and `wget` are both missing.

## Usage

```sh
getit [-v] [-o OUTFILE] URL
```

Options:

- `-o OUTFILE` — write to this path. The default is the basename of the URL.
- `-v` — print each method it tries and the method that wins.

Examples:

```sh
getit https://example.com/app.tar.gz
getit -o /tmp/out.bin https://example.com/file.bin
getit -v https://example.com/         # show which method downloaded the file
```

Exit code:

- `0` — the file downloaded.
- `1` — no method worked.
- `2` — wrong arguments.

## Methods it tries, in order

`getit` orders methods by two rules. It puts the most common tools first. It
puts the most capable tools first. A capable tool follows redirects, speaks
HTTPS, and checks the HTTP status for you.

| Order | Method            | HTTPS | Redirects | Notes                                  |
|-------|-------------------|-------|-----------|----------------------------------------|
| 1     | `curl`            | yes   | yes       | First choice on most systems.          |
| 2     | `wget`            | yes   | yes       | Common on older and GNU systems.       |
| 3     | `busybox wget`    | build | yes       | Present on Alpine and BusyBox images.  |
| 4     | `fetch`           | yes   | yes       | Default on FreeBSD.                    |
| 5     | `python3`         | yes   | yes       | `urllib`, uses the system CA store.    |
| 6     | `python2`         | yes   | yes       | `urllib2`, for old systems.            |
| 7     | `perl`            | yes   | yes       | `HTTP::Tiny`, a core module.           |
| 8     | `ruby`            | yes   | yes       | `open-uri`.                            |
| 9     | `php`             | yes   | yes       | Needs `allow_url_fopen`.               |
| 10    | `node`            | yes   | yes       | Global `fetch`, Node 18 and later.     |
| 11    | `bun`             | yes   | yes       | Global `fetch`.                        |
| 12    | `deno`            | yes   | yes       | Runs with network and write access.    |
| 13    | `openssl s_client`| yes   | no        | Raw TLS socket. Last resort for HTTPS. |
| 14    | `nc`              | no    | no        | Raw TCP socket. HTTP only.             |
| 15    | `bash /dev/tcp`   | no    | no        | Bash builtin. HTTP only. No tools.     |

For HTTPS, methods 14 and 15 do not run. For plain HTTP, method 13 does not run.

### Warning: the raw-socket methods are best-effort

Methods 13 to 15 speak HTTP by hand. They accept only a `2xx` response. On a
redirect or an error, they fail and `getit` moves on. They do not rewrite
binary data, but the header strip uses `sed`. A binary file can arrive
imperfect. Use these methods to fetch a text file or a script. For a binary
file, one of methods 1 to 12 must be present.

## Get the script onto a machine with no editor

You do not need an editor. You often do not need a file. Pick the first tier
that works.

### Tier 1: paste the function, run it now

Paste the whole script into the shell. The script defines a `getit` function
and does not download on paste. Then call it:

```sh
# paste the contents of getit here, then:
getit https://example.com/app.tar.gz
```

The same works with `source`:

```sh
. ./getit          # defines getit, downloads nothing
getit URL
```

### Tier 2: write a file with a here-document

`cat > FILE` writes a file with no editor. It works in `bash`, `dash`,
BusyBox `ash`, `zsh`, and `ksh`.

```sh
cat > getit <<'EOF'
# paste the whole script here
EOF
chmod +x getit
```

Warning: keep the quotes around `'EOF'`. The quotes stop the shell from
expanding `$var`, backticks, and `!` in the pasted text. Without the quotes,
the shell changes the script.

### Tier 3: paste a Base64 blob

A raw paste can break. The cause is a control character, a stripped leading
space, or a transport that eats bytes. Encode the script first. The blob is
plain ASCII and survives any transport.

On your machine:

```sh
base64 getit | pbcopy            # macOS
base64 getit | xclip -selection clipboard   # Linux
```

On the target:

```sh
base64 -d > getit <<'EOF'
# paste the base64 blob here
EOF
chmod +x getit
```

`base64` ships in coreutils and BusyBox. It is present more often than `curl`.

### Tier 4: bootstrap over the network with Bash

`getit` needs a shell. A `bash` shell is itself a download method through
`/dev/tcp`. So a small pasted snippet can fetch the full script over plain
HTTP:

```sh
exec 3<>/dev/tcp/example.com/80
printf 'GET /getit HTTP/1.0\r\nHost: example.com\r\nConnection: close\r\n\r\n' >&3
sed '1,/^\r\{0,1\}$/d' <&3 > getit
chmod +x getit
```

Warning: this snippet works over plain HTTP only. It does not follow
redirects. Use it only when the script is on a plain HTTP URL.

## Requirements

The script itself needs a POSIX shell and five common tools:

- `sh`
- `sed`
- `basename`
- `cat`
- `rm`

All five ship in coreutils and BusyBox. Each download method needs its own
tool from the table above.

## How it works

`getit` reads the URL into scheme, host, port, and path. It checks each method
with `command -v`. It runs the first method that is present. On success, it
prints nothing, or with `-v` it prints the winning method. On failure, it tries
the next method.

The `/dev/tcp` method is a Bash builtin. In strict POSIX `sh` it is a syntax
error. So `getit` keeps that method in a separate function. The function runs
only when `BASH_VERSION` is set.
