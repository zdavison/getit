# getit

Download a file with whatever the machine already has.

`getit` tries `curl`, `wget`, `python`, `perl`, `node`, `openssl`, and bash `/dev/tcp` in turn. It stops at the first that works.

## Install

Paste this into any shell. It writes the whole script to `getit` with no download tool, no editor, and no network.

```sh
cat > getit <<'__GETIT_EOF__' && chmod +x getit
#!/bin/sh
# getit [-v] [-o OUT] URL — download URL with whatever the machine has.
getit() {
	v= o=
	while [ $# -gt 0 ]; do
		case $1 in
			-v) v=1 ;;
			-o) o=$2; shift ;;
			-o*) o=${1#-o} ;;
			-*) echo "getit: bad option $1" >&2; return 2 ;;
			*) u=$1 ;;
		esac
		shift
	done
	[ -n "${u:-}" ] || { echo "usage: getit [-v] [-o OUT] URL" >&2; return 2; }
	[ -n "$o" ] || o=$(basename "$u"); [ "$o" ] && [ "$o" != / ] || o=index.html
	r=${u#*://}; s=${u%%://*}; hp=${r%%/*}; p=/${r#*/}; [ "$r" = "$hp" ] && p=/
	h=${hp%%:*}; q=${hp##*:}; [ "$q" = "$hp" ] && { [ "$s" = https ] && q=443 || q=80; }
	has() { command -v "$1" >/dev/null 2>&1; }
	ok() { [ "$v" ] && echo "getit: via $1" >&2; return 0; }

	has curl && curl -fsSL -o "$o" "$u" && { ok curl; return; }
	has wget && wget -qO "$o" "$u" && { ok wget; return; }
	has busybox && busybox wget -qO "$o" "$u" 2>/dev/null && { ok busybox; return; }
	has fetch && fetch -qo "$o" "$u" && { ok fetch; return; }
	has python3 && python3 -c 'import sys,urllib.request as R;R.urlretrieve(*sys.argv[1:])' "$u" "$o" 2>/dev/null && { ok python3; return; }
	has python2 && python2 -c 'import sys,urllib2;open(sys.argv[2],"wb").write(urllib2.urlopen(sys.argv[1]).read())' "$u" "$o" 2>/dev/null && { ok python2; return; }
	has perl && perl -MHTTP::Tiny -e 'exit(!HTTP::Tiny->new->mirror($ARGV[0],$ARGV[1])->{success})' "$u" "$o" 2>/dev/null && { ok perl; return; }
	has ruby && ruby -ropen-uri -e 'IO.copy_stream(URI.open(ARGV[0]),ARGV[1])' "$u" "$o" 2>/dev/null && { ok ruby; return; }
	has php && php -r 'exit(@copy($argv[1],$argv[2])?0:1);' "$u" "$o" 2>/dev/null && { ok php; return; }
	for j in node bun; do
		has $j && GU=$u GO=$o $j -e 'const f=require("fs");fetch(process.env.GU).then(r=>r.ok?r.arrayBuffer():process.exit(1)).then(b=>f.writeFileSync(process.env.GO,Buffer.from(b))).catch(()=>process.exit(1))' 2>/dev/null && [ -s "$o" ] && { ok $j; return; }
	done
	has deno && GU=$u GO=$o deno eval --allow-net --allow-env --allow-write 'const r=await fetch(Deno.env.get("GU"));if(!r.ok)Deno.exit(1);await Deno.writeFile(Deno.env.get("GO"),new Uint8Array(await r.arrayBuffer()))' 2>/dev/null && [ -s "$o" ] && { ok deno; return; }

	t=${TMPDIR:-/tmp}/getit.$$
	req() { printf 'GET %s HTTP/1.0\r\nHost: %s\r\nConnection: close\r\n\r\n' "$p" "$h"; }
	body() { case $(sed -n '1s/\r$//;1s/^HTTP[^ ]* \([0-9][0-9][0-9]\).*/\1/p' "$t") in 2??) ;; *) return 1 ;; esac; sed '1,/^\r\{0,1\}$/d' "$t" >"$o"; [ -s "$o" ]; }
	[ "$s" = https ] && has openssl && { req | openssl s_client -quiet -connect "$h:$q" >"$t" 2>/dev/null && body && { rm -f "$t"; ok openssl; return; }; rm -f "$t"; }
	[ "$s" != https ] && has nc && { req | nc "$h" "$q" >"$t" 2>/dev/null && body && { rm -f "$t"; ok nc; return; }; rm -f "$t"; }
	[ "$s" != https ] && [ -n "${BASH_VERSION:-}" ] && { ( exec 2>/dev/null 3<>"/dev/tcp/$h/$q" || exit 1; req >&3; cat <&3 >"$t" ) && body && { rm -f "$t"; ok /dev/tcp; return; }; rm -f "$t"; }

	rm -f "$t"; [ -s "$o" ] || rm -f "$o" 2>/dev/null
	echo "getit: no method worked for $u" >&2; return 1
}
case $0 in *getit*) getit "$@" ;; esac
__GETIT_EOF__
```

## Use

```sh
./getit https://example.com/app.tar.gz
./getit -o out.bin https://example.com/file.bin
./getit -v https://example.com/          # show which method won
```

<https://zdavison.github.io/getit/>
