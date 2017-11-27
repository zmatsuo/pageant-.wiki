
# WSLから pageant+ を利用する

WSL([Windows Subsystem for Linux](https://ja.wikipedia.org/wiki/Windows_Subsystem_for_Linux))から
windowsのpageant+を利用する方法。

基本的なコンセプト
```
ssh on WSL
↑
↓
[WSL]$SSH_AUTH_SOCK
↑
(socat on WSL)
↓
[Windows]localhost:8080
↑
(socat on cygwin)
↓
[Windows]$SSH_AUTH_SOCK
↑
↓
pageant+
```
pageant(windows) + ssh-pageant(cygwin) の場合も同様に使えると思います。

WSLからsocatで中継すれば良いことがわかったので、
pageant+にsocatでつなぐ口を作れるようにしようと思います。

## 実際のコマンド

### WSL側

```
socat UNIX-LISTEN:$SSH_AUTH_SOCK,fork TCP:127.0.0.1:8080 &
```

予めsocatをインストールしておいてください。

### Cygwin側

```
socat tcp4-listen:8080,range=127.0.0.1/32,fork UNIX-CONNECT:`cygpath $SSH_AUTH_SOCK`
```

予めsocatをインストールしておいてください。

## もっと便利な方法

### cygwin側

- Windowsのショートカットを作って
- ショートカットのリンク先を次のようにする(パスなど調整してください)
- `C:\cygwin64\bin\run.exe /bin/nohup /bin/socat tcp4-listen:8080,range=127.0.0.1/32,fork UNIX-CONNECT:/your/sock/path/.ssh-pageant`
- スタートアップにいれて、自動的に起動するようにする

### .bashrc

.bashrcに次の内容を入れる
```
# ssh agent
if [ -z "$SSH_AUTH_SOCK" ]; then
	export SSH_AUTH_SOCK="$HOME/.ssh/.ssh-agent-$OSTYPE"
fi
ssh-add -l >& /dev/null
if [ $? -eq 2 ]; then
	case "$OSTYPE" in
		"linux-gnu" )
			grep Microsoft /proc/version > /dev/null
			if [ "$?" -eq 0 ]; then
				count=`ps aux | grep socat | grep $SSH_AUTH_SOCK | wc -l`
				if [ $count = 0 ]; then
					if [ -e "$SSH_AUTH_SOCK" ]; then
						rm $SSH_AUTH_SOCK
					fi
					start-stop-daemon --oknodo --quiet --start --background --exec /usr/bin/socat -- UNIX-LISTEN:$SSH_AUTH_SOCK,fork TCP:127.0.0.1:8080
				fi
			else
				count=`ps aux | grep ssh-agent | grep -v grep | wc -l`
				if [ $count = 0 ]; then
					if [ -e "$SSH_AUTH_SOCK" ]; then
						rm $SSH_AUTH_SOCK
					fi
					eval `ssh-agent -a $SSH_AUTH_SOCK`
				fi
			fi
			;;
		"msys" | "cygwin" )   # git for windows = msys2(msys)
			#if [ -f "/usr/bin/ssh-pageant" ]; then
			#	eval `/usr/bin/ssh-pageant -r -a $SSH_AUTH_SOCK`
			#fi
			echo ssh-pagent is absent
			;;
		* )
			;;
	esac
fi
```

- WSL、msysなどでもpagent+が利用できます。
- ubuntu,debianなどへssh agent forwardingあり(`ssh -A`)で接続すると、
  ローカル(手元)のssh-agentが利用できます。
  なしの場合は起動したssh-agentを利用します。


