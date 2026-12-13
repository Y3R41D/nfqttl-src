# Build (aarch64, static, sin NDK)

El binario se compila entero desde este repo con `zig`, que trae su propio
toolchain y libc musl: no hace falta el NDK ni autotools.

```sh
mise use -g zig
zig cc -target aarch64-linux-musl -O2 -s -static -std=gnu11 -D_GNU_SOURCE \
  -D_UAPI_LINUX_TCP_H -D__USE_BSD -D_UAPI_NFNETLINK_H -DHAVE_LIBMNL \
  -I. -Ilib/libnetlink/include/uapi -Ilib/libnetlink/include \
  -Ilib/libmnl/include -Ilib/libnetfilter_queue/include \
  -Ilib/libnetfilter_queue -Ilib/libnetfilter_queue/src \
  -Ilib/libnfnetlink/include -Iinclude \
  nfqttl.c lib/libnetlink/libnetlink.c \
  lib/libnfnetlink/src/iftable.c lib/libnfnetlink/src/rtnl.c lib/libnfnetlink/src/libnfnetlink.c \
  lib/libmnl/src/attr.c lib/libmnl/src/socket.c lib/libmnl/src/nlmsg.c lib/libmnl/src/callback.c \
  lib/libnetfilter_queue/src/libnetfilter_queue.c lib/libnetfilter_queue/src/nlmsg.c \
  lib/libnetfilter_queue/src/extra/ipv4.c lib/libnetfilter_queue/src/extra/ipv6.c \
  lib/libnetfilter_queue/src/extra/tcp.c lib/libnetfilter_queue/src/extra/pktbuff.c \
  lib/libnetfilter_queue/src/extra/checksum.c \
  -o nfqttl
```

`config.h` es el que genera `configure`; se commitea para poder compilar sin
autotools.

El binario resultante es **static** (no depende de `/system/bin/linker64`), que
es lo que usa el modulo desde `libs/arm64-v8a/nfqttl`.

## Notas del fork

Los cambios estan pensados para el modulo
[Y3R41D/nfqttl](https://github.com/Y3R41D/nfqttl) (v3.0), que ademas mueve el
encolado de trafico reenviado de `PREROUTING` a `FORWARD` en `supervisor.sh`.
El fix del kernel panic (`net/core/skbuff.c:2098`, `ip_forward` -> `skb_cow`)
necesita las dos partes: las reglas y estos chequeos.
