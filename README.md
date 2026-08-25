# getit

Download a file with whatever the machine already has.

Paste this into any shell. It prompts for a URL and a filename, then downloads the file with the first of `curl`, `wget`, `python`, `perl`, `node`, `openssl`, or bash `/dev/tcp` that works. Nothing is installed.

```sh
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
	[ -n "${u:-}" ] || { i=1; printf 'URL: ' >&2; read -r u 2>/dev/null </dev/tty || return 2; }
	[ -n "${u:-}" ] || { echo "usage: getit [-v] [-o OUT] URL" >&2; return 2; }
	d=$(basename "$u"); [ "$d" ] && [ "$d" != / ] || d=index.html
	[ -n "$o" ] || { [ "${i:-}" ] && { printf 'save as [%s]: ' "$d" >&2; read -r o 2>/dev/null </dev/tty; }; [ -n "$o" ] || o=$d; }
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
getit -v
```

<https://zdavison.github.io/getit/>
