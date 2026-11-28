# OpenWrt 23.05, the release GL.iNet firmware 4.x is built on, with LuCI
# and Lua (cjson, UCI) for the GL panel module's stand-in. For the tests.
FROM openwrt/rootfs:x86-64-23.05.6
RUN mkdir -p /var/lock /var/run && for i in 1 2 3 4 5; do opkg update && opkg install luci-light lua lua-cjson libuci-lua && break; [ $i = 5 ] && exit 1; sleep 15; done && rm -rf /tmp/opkg-lists
