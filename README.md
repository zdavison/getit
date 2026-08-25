# getit

Download a file with whatever the machine already has.

`getit` is one POSIX `sh` script. It tries `curl`, `wget`, `python`, `perl`, `node`, `openssl`, and bash `/dev/tcp` in turn. It stops at the first method that works.

## Install

Paste this into any shell. It writes the whole script to a file named `getit`. It needs no download tool, no editor, and no network. Use the copy button on the block.

```sh
cat > getit <<'__GETIT_EOF__' && chmod +x getit
#!/bin/sh
# getit — download a URL by whatever means the box happens to have.
# Tries real HTTP clients first, then language runtimes, then raw sockets,
# stopping at the first that succeeds. POSIX sh; no bashisms in the driver.
#
# Usage:  getit [-v] [-o OUTFILE] URL
#         getit https://example.com/file.tgz
#         getit -v -o out.bin https://example.com/file.bin
#
# Also usable as a pasteable function: paste this whole file into a shell,
# then call `getit URL`. The invocation at the bottom is guarded so sourcing
# it does not trigger a download.

getit() {
	_gi_verbose=0
	_gi_out=
	while [ $# -gt 0 ]; do
		case $1 in
			-v|--verbose) _gi_verbose=1 ;;
			-o|--output) shift; _gi_out=$1 ;;
			-o*) _gi_out=${1#-o} ;;
			-h|--help)
				echo "usage: getit [-v] [-o OUTFILE] URL" >&2
				return 2 ;;
			-*) echo "getit: unknown option: $1" >&2; return 2 ;;
			*) _gi_url=$1 ;;
		esac
		shift
	done

	[ -n "${_gi_url:-}" ] || { echo "usage: getit [-v] [-o OUTFILE] URL" >&2; return 2; }
	[ -n "$_gi_out" ] || _gi_out=$(basename "$_gi_url")
	[ -n "$_gi_out" ] && [ "$_gi_out" != "/" ] || _gi_out=index.html

	_gi_scheme=$(printf '%s' "$_gi_url" | sed -n 's,^\([a-zA-Z][a-zA-Z0-9+.-]*\)://.*,\1,p')
	_gi_rest=${_gi_url#*://}
	_gi_hostport=${_gi_rest%%/*}
	_gi_path=/${_gi_rest#*/}
	[ "$_gi_rest" = "$_gi_hostport" ] && _gi_path=/
	_gi_host=${_gi_hostport%%:*}
	_gi_port=${_gi_hostport##*:}
	[ "$_gi_port" = "$_gi_hostport" ] && { [ "$_gi_scheme" = https ] && _gi_port=443 || _gi_port=80; }

	_gi_log() { [ "$_gi_verbose" = 1 ] && echo "getit: trying $*" >&2; return 0; }
	_gi_win() { [ "$_gi_verbose" = 1 ] && echo "getit: got $_gi_out via $1" >&2; return 0; }
	_gi_has() { command -v "$1" >/dev/null 2>&1; }

	# --- Tier 1: real HTTP clients (HTTPS + redirects for free) ---------------
	if _gi_has curl; then
		_gi_log curl
		if curl -fsSL -o "$_gi_out" "$_gi_url"; then _gi_win curl; return 0; fi
	fi
	if _gi_has wget; then
		_gi_log wget
		if wget -q -O "$_gi_out" "$_gi_url"; then _gi_win wget; return 0; fi
	fi
	if _gi_has busybox && busybox wget --help >/dev/null 2>&1; then
		_gi_log "busybox wget"
		if busybox wget -O "$_gi_out" "$_gi_url" >/dev/null 2>&1; then _gi_win "busybox wget"; return 0; fi
	fi
	if _gi_has fetch; then   # FreeBSD
		_gi_log fetch
		if fetch -q -o "$_gi_out" "$_gi_url"; then _gi_win fetch; return 0; fi
	fi

	# --- Tier 2: language runtimes (HTTPS + redirects, uses system CAs) --------
	if _gi_has python3; then
		_gi_log python3
		if python3 - "$_gi_url" "$_gi_out" 2>/dev/null <<'PY' ; then _gi_win python3; return 0; fi
import sys, urllib.request
req = urllib.request.Request(sys.argv[1], headers={"User-Agent": "getit"})
with urllib.request.urlopen(req) as r, open(sys.argv[2], "wb") as f:
    while True:
        chunk = r.read(65536)
        if not chunk: break
        f.write(chunk)
PY
	fi
	if _gi_has python2; then
		_gi_log python2
		if python2 - "$_gi_url" "$_gi_out" 2>/dev/null <<'PY' ; then _gi_win python2; return 0; fi
import sys, urllib2
r = urllib2.urlopen(urllib2.Request(sys.argv[1], headers={"User-Agent": "getit"}))
open(sys.argv[2], "wb").write(r.read())
PY
	fi
	if _gi_has perl; then
		_gi_log "perl HTTP::Tiny"
		if perl -MHTTP::Tiny -e 'exit(HTTP::Tiny->new->mirror($ARGV[0],$ARGV[1])->{success}?0:1)' "$_gi_url" "$_gi_out" 2>/dev/null; then
			_gi_win "perl HTTP::Tiny"; return 0
		fi
	fi
	if _gi_has ruby; then
		_gi_log ruby
		if ruby -ropen-uri -e 'URI.open(ARGV[0]){|i| IO.copy_stream(i, ARGV[1])}' "$_gi_url" "$_gi_out" 2>/dev/null; then
			_gi_win ruby; return 0
		fi
	fi
	if _gi_has php; then
		_gi_log php
		if php -r 'exit(@copy($argv[1],$argv[2])?0:1);' "$_gi_url" "$_gi_out" 2>/dev/null; then _gi_win php; return 0; fi
	fi
	# node/bun share one script (global fetch, require, Buffer, process.env);
	# deno needs its own (permission flags, Deno.* API). URL/out passed via env
	# to sidestep per-runtime argv differences.
	for _gi_js in node bun; do
		if _gi_has "$_gi_js"; then
			_gi_log "$_gi_js"
			if GETIT_URL=$_gi_url GETIT_OUT=$_gi_out "$_gi_js" -e '
				const fs = require("fs");
				fetch(process.env.GETIT_URL)
					.then(r => { if (!r.ok) process.exit(1); return r.arrayBuffer(); })
					.then(b => fs.writeFileSync(process.env.GETIT_OUT, Buffer.from(b)))
					.catch(() => process.exit(1));' 2>/dev/null && [ -s "$_gi_out" ]; then
				_gi_win "$_gi_js"; return 0
			fi
		fi
	done
	if _gi_has deno; then
		_gi_log deno
		if GETIT_URL=$_gi_url GETIT_OUT=$_gi_out deno eval --allow-net --allow-env --allow-write '
			const r = await fetch(Deno.env.get("GETIT_URL"));
			if (!r.ok) Deno.exit(1);
			await Deno.writeFile(Deno.env.get("GETIT_OUT"), new Uint8Array(await r.arrayBuffer()));' \
			2>/dev/null && [ -s "$_gi_out" ]; then
			_gi_win deno; return 0
		fi
	fi

	# --- Tier 3: raw sockets (last resort) ------------------------------------
	# openssl handles TLS; nc/dev-tcp are plaintext HTTP only. These speak HTTP
	# by hand: they do NOT follow redirects and — unlike the clients above — must
	# check the status line themselves, or a 3xx/4xx/5xx body gets saved as if it
	# were the file. _gi_save_body enforces 2xx. High-level clients come first
	# precisely because they handle redirects and status for free.
	_gi_tmp=${TMPDIR:-/tmp}/getit.$$
	if [ "$_gi_scheme" = https ] && _gi_has openssl; then
		_gi_log "openssl s_client"
		if _gi_req | openssl s_client -quiet -connect "$_gi_host:$_gi_port" >"$_gi_tmp" 2>/dev/null \
			&& _gi_save_body; then
			rm -f "$_gi_tmp"; _gi_win "openssl s_client"; return 0
		fi
		rm -f "$_gi_tmp"
	fi
	if [ "$_gi_scheme" != https ] && _gi_has nc; then
		_gi_log "nc"
		if _gi_req | nc "$_gi_host" "$_gi_port" >"$_gi_tmp" 2>/dev/null \
			&& _gi_save_body; then
			rm -f "$_gi_tmp"; _gi_win "nc"; return 0
		fi
		rm -f "$_gi_tmp"
	fi
	if [ "$_gi_scheme" != https ] && [ -n "${BASH_VERSION:-}" ]; then
		_gi_log "bash /dev/tcp"
		if _gi_devtcp && _gi_save_body; then
			rm -f "$_gi_tmp"; _gi_win "bash /dev/tcp"; return 0
		fi
		rm -f "$_gi_tmp"
	fi

	# A failed curl/wget attempt truncates the target to an empty file; don't
	# leave that 0-byte artifact behind. A non-empty file is left as-is.
	[ -f "$_gi_out" ] && [ ! -s "$_gi_out" ] && rm -f "$_gi_out"
	echo "getit: no working download method for $_gi_url" >&2
	return 1
}

# The by-hand HTTP/1.0 request shared by the raw-socket methods.
_gi_req() {
	printf 'GET %s HTTP/1.0\r\nHost: %s\r\nUser-Agent: getit\r\nConnection: close\r\n\r\n' \
		"$_gi_path" "$_gi_host"
}

# Accept only a 2xx response; strip headers from _gi_tmp into the output file.
# Guards the raw paths against silently saving an error or redirect page.
_gi_save_body() {
	_gi_code=$(sed -n '1s/\r$//;1s/^[Hh][Tt][Tt][Pp][^ ]* \([0-9][0-9][0-9]\).*/\1/p' "$_gi_tmp")
	case $_gi_code in
		2[0-9][0-9]) ;;
		*) return 1 ;;
	esac
	sed '1,/^\r\{0,1\}$/d' "$_gi_tmp" > "$_gi_out"
	[ -s "$_gi_out" ]
}

# Separated out because /dev/tcp is a bash-only builtin and would be a syntax
# error in a strict POSIX sh; only ever reached when BASH_VERSION is set.
# The socket work runs in a subshell so `exec`'s stderr redirect and any
# redirection-failure exit stay contained and never touch the caller's fd 2.
# Writes the full response (headers included) to _gi_tmp; the caller runs
# _gi_save_body to check status and strip headers.
_gi_devtcp() {
	(
		exec 2>/dev/null
		exec 3<>"/dev/tcp/$_gi_host/$_gi_port" || exit 1
		_gi_req >&3
		cat <&3 > "$_gi_tmp"
	)
}

# Run only when executed directly (argv0 contains "getit"), not when pasted
# into an interactive shell or sourced (argv0 is then the shell name).
case "$0" in
	*getit*) getit "$@" ;;
esac
__GETIT_EOF__
```

## Use

```sh
./getit https://example.com/app.tar.gz
./getit -o out.bin https://example.com/file.bin
./getit -v https://example.com/          # show which method won
```

Full instructions and the method table: <https://zdavison.github.io/getit/>
