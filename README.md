### Set Java 1.8  
```sh
export PAGER=cat
V=$(sdk list java | grep -oE '\b8\.0\.[0-9.+]+-tem' | head -n 1)
echo "Se cai: $V"
if [ -n "$V" ]; then
  sdk install java "$V"
  sdk default java "$V"
  sdk use java "$V"
  hash -r
  java -version
else
  sdk list java | grep -E ' 8\.'
fi
```


### Install
```sh
sudo apt update
sudo apt install p7zip-full -y

mkdir rlcraft-server
cd rlcraft-server

7z x forge.zip
wget -c -O forge.zip "https://maven.minecraftforge.net/net/minecraftforge/forge/1.12.2-14.23.5.2864/forge-1.12.2-14.23.5.2864-installer.jar"

7z x rlcraft.zip
wget -c -O rlcraft.zip "https://mediafilez.forgecdn.net/files/4612/990/RLCraft%20Server%20Pack%201.12.2%20-%20Release%20v2.9.3.zip"

java -jar forge-1.12.2-14.23.5.2864-installer.jar --installServer
```

### RUN.SH
```sh
#!/bin/bash
java -Dfile.encoding=UTF-8 -Xms128M -XX:MaxRAMPercentage=95.0 -XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200 -XX:+UnlockExperimentalVMOptions -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 -XX:G1HeapRegionSize=8M -XX:G1ReservePercent=20 -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4 -XX:InitiatingHeapOccupancyPercent=15 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=5 -XX:SurvivorRatio=32 -XX:+PerfDisableSharedMem -XX:MaxTenuringThreshold=1 -Dusing.aikars.flags=https://mcflags.emc.gs/ -Daikars.new.flags=true -Dlog4j2.formatMsgNoLookups=true -Duser.timezone="Asia/Ho_Chi_Minh" -jar forge-1.12.2-14.23.5.2864.jar
```
