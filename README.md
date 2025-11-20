## how to install & run davinci resolve on fedora 43

### download & install davinci resolve
after downloading, extract the directory and cd into it; afterwards, run the following (for YOUR davinci resolve version)
```bash
SKIP_PACKAGE_CHECK=1 ./DaVinci_Resolve_20.2.3_Linux.run
```

### dependencies
make sure to install the following dependencies
```bash
sudo dnf install -y libxcrypt-compat python3.11 python3.11-libs
```

### wrapper
create the following wrapper
```bash
sudo tee '/usr/local/bin/resolve-wrapper' <<EOF
#!/usr/bin/env bash

LIB="/usr/lib64/libpython3.11.so.1.0"
if [[ ! -f "$LIB" ]]; then
   echo "Missing $LIB – install python3.11-libs" >&2
   exit 1
fi

export LD_PRELOAD="$LIB${LD_PRELOAD:+:$LD_PRELOAD}"
export QT_QPA_PLATFORM=xcb
export __GL_THREADED_OPTIMIZATIONS=0
export QT_AUTO_SCREEN_SCALE_FACTOR=0
export QT_SCALE_FACTOR=2
export QT_DEVICE_PIXEL_RATIO=2
export LD_LIBRARY_PATH="/opt/resolve/libs:/usr/lib64${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
exec /opt/resolve/bin/resolve "$@"
EOF
```

... and make it executable!
```bash
sudo chmod +x /usr/local/bin/resolve-wrapper  
```
afterwards, overwrite the default .desktop file 
```bash
sudo tee '/usr/share/applications/com.blackmagicdesign.resolve.desktop' <<EOF
[Desktop Entry]
Version=1.0
Type=Application
Name=DaVinci Resolve
GenericName=DaVinci Resolve
Comment=Revolutionary new tools for editing, visual effects, color correction and professional audio post production, all in a single application!
Path=/opt/resolve/
Exec=/usr/local/bin/resolve-wrapper %U
TryExec=/usr/local/bin/resolve-wrapper
Terminal=false
MimeType=application/x-resolveproj;
Icon=/opt/resolve/graphics/DV_Resolve.png
StartupNotify=true
Name[en_US]=DaVinci Resolve
EOF
```
... update the desktop database
```bash
sudo update-desktop-database
```
and voila!
