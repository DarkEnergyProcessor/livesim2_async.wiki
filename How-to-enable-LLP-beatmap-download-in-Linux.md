If you notice that you can't download LLP beatmap, then you can follow these steps. This tutorial assume you're using Ubuntu or Debian, but it should similar for other Linux distro.

Prerequists:
* Live Simulator: 2 v2.0.0 or later (v2.0-beta and v2.0-RC version is NOT supported)

What we'll do:
* Install LuaSec (along with it's dependencies).

1. Install Luarocks (Lua package manager) and libSSL development libraries.  
   `sudo apt-get install libssl-dev luarocks`
2. Install Luasec using LuaRocks.  
   `sudo luarocks install luasec`
3. Start Live Simulator: 2 again and verify if you see "HTTPS" in the main menu.
