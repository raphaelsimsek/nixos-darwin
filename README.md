# nixos-darwin
NixOS and Darwin/Mac config

# Installation
```
sudo mkdir -p /etc/nix-darwin
sudo chown $(id -nu):$(id -ng) /etc/nix-darwin
cd /etc/nix-darwin

# To use Nixpkgs unstable:
nix flake init -t nix-darwin/master
sed -i '' "s/simple/$(scutil --get LocalHostName)/" flake.nix
```
# To use Nixpkgs unstable:
```
sudo nix run nix-darwin/master#darwin-rebuild -- switch
```
## Build Nix Config
```
sudo darwin-rebuild switch --flake /etc/nix-darwin
```

# Current Firefox addons
- AdNauseam
- Bitwarden
- SponsorBlock

# Current Brew packages & casks
## Formulae
```
aom                     libass                  libxau                  pixman
aribb24                 libassuan               libxcb                  pkcs11-helper
asciinema               libb2                   libxdmcp                popt
brotli                  libbluray               libxext                 python@3.14
ca-certificates         libdeflate              libxrender              rav1e
cairo                   libevent                little-cms2             readline
certifi                 libgcrypt               lpeg                    rubberband
cjson                   libgpg-error            luajit                  sdl2
dav1d                   libidn2                 luv                     sevenzip
ffmpeg                  libksba                 lz4                     snappy
flac                    libmicrohttpd           lzo                     speex
fontconfig              libnghttp2              mbedtls                 sqlite
freetype                libogg                  miniupnpc               srt
frei0r                  libpng                  mpdecimal               svt-av1
fribidi                 librist                 mpg123                  tesseract
gettext                 libsamplerate           ncurses                 theora
giflib                  libsndfile              neovim                  transmission-cli
glib                    libsodium               nettle                  tree-sitter
gmp                     libsoxr                 npth                    unbound
gnupg                   libssh                  ntp                     unibilium
gnutls                  libtasn1                opencore-amr            utf8proc
gptfdisk                libtiff                 openexr                 vdirsyncer
graphite2               libudfread              openjpeg                watch
harfbuzz                libunibreak             openjph                 webp
highway                 libunistring            openssl@3               x264
icu4c@77                libusb                  openvpn                 x265
imath                   libuv                   opus                    xorgproto
jpeg-turbo              libvidstab              p11-kit                 xvid
jpeg-xl                 libvmaf                 pango                   xz
lame                    libvorbis               pcre2                   zeromq
leptonica               libvpx                  pinentry                zimg
libarchive              libx11                  pinentry-mac            zstd
```
## Casks
```
anytype                         hoppscotch                      rectangle
audacity                        kitty                           rustdesk
cursor                          libreoffice                     signal
discord                         librewolf                       spotify
element                         nextcloud                       transmission
firefox                         nvidia-geforce-now              utm
font-atkinson-hyperlegible-mono obsidian                        visual-studio-code
font-atkinson-hyperlegible-next orbstack                        vlc
font-nothing-you-could-do       pomatez                         webex
gdisk                           postman                         whatsapp
ghostty                         rawtherapee                     zed
grayjay                         raycast                         iina
```

# Modifications / Nix Declarative ToDo: 
- Running Raycast instead of Spotlight
- Minimize animations with "reduce motion" setting in Accessibility
- Install Fonts
- Setup default apps (LibreWolf + LibreOffice + Spotify + Anytype)
- Change Dock Position to left
- Fill Dock (Finder + LibreWolf + Anytype + Mail + Maps + Ghostty + Signal)
- Disable Auto Correct
- Setup LibreWolf Extensions (uBlock + SponsorBlock + Bitwarden)
- Setup Screen-Partition Shortcuts (Ctrl + Cmd + Left, Ctrl + Cmd + Right, Ctrl + Cmd + Top, Ctrl + Cmd + Bottom)
- Setup Email / Thunderbird 
- Add Speaker Volume + Keyboard Brightness in Status Bar
- Reduce Motion Setting
- Hot Corner Top Left Mission Control
