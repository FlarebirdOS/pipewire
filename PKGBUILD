pkgname=(
    pipewire
    libpipewire
    alsa-card-profiles
    pipewire-docs
    pipewire-libcamera
    pipewire-audio
    pipewire-alsa
    pipewire-ffado
    pipewire-jack-client
    pipewire-jack
    pipewire-pulse
    pipewire-roc
    gst-plugin-pipewire
    pipewire-zeroconf
    pipewire-v4l2
    pipewire-x11-bell
    pipewire-session-manager
    pulse-native-provider
)
pkgbase=pipewire
pkgver=1.4.8
pkgrel=1
pkgdesc="Low-latency audio/video router and processor"
arch=('x86_64')
url="https://pipewire.org"
license=('MIT')
makedepends=(
    'alsa-lib'
    'avahi'
    'bluez'
    'dbus'
    'doxygen'
    'git'
    'glib2'
    'glib2-devel'
    'graphviz'
    'gst-plugins-base'
    'jack2'
    'libcamera'
    'libcanberra'
    'libebur128'
    'libfdk-aac'
    'libffado'
    'libfreeaptx'
    'liblc3'
    'libldac'
    'libmysofa'
    'libpulse'
    'libsndfile'
    'libusb'
    'libx11'
    'libxfixes'
    'lilv'
    'meson'
    'ncurses'
    'opus'
    'python-docutils'
    'readline'
    'roc-toolkit'
    'rtkit'
    'sbc'
    'sdl2'
    'systemd'
    'valgrind'
    'webrtc-audio-processing-1'
)
source=(git+https://gitlab.freedesktop.org/pipewire/pipewire.git#tag=${pkgver})
sha256sums=(6e2ebb59156d39b1309a67107499418ee0dc9cb5fbcf1d5f6b44545a5e0ce6ac)

prepare() {
    cd ${pkgbase}

    # Fix xruns
    # https://gitlab.archlinux.org/archlinux/packaging/packages/pipewire/-/issues/21
    git cherry-pick -n 3e574b314a7d73801fe3aac012cf6671bb1f5575 \
                        24ab601201223e05950bb8133be5d77526de1997

    # Fix libcamera
    git cherry-pick -n 8f35e18d18b18b8db959793fe73fc594e5da8cd5
}

build() {
    cd ${pkgbase}

    local meson_args=(
        -D bluez5-codec-lc3plus=disabled
        -D docs=enabled
        -D jack-devel=true
        -D libjack-path=/usr/lib64
        -D man=enabled
        -D rlimits-install=false
        -D selinux=disabled
        -D session-managers=[]
        -D snap=disabled
        -D udevrulesdir=/usr/lib/udev/rules.d
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package_pipewire() {
    license+=(
        'LGPL-2.1-or-later'
    )
    depends=(
        'dbus'
        'gcc-libs'
        'glib2'
        'glibc'
        "libpipewire=${pkgver}-${pkgrel}"
        'ncurses'
        'readline'
        'systemd-libs'
    )
    install=pipewire.install
    
    cd ${pkgbase}

    ${meson_install} ${pkgdir}

    # Replace copies with symlinks
    for _f in pipewire-{aes67,avb,pulse}; do
        cmp ${pkgdir}/usr/bin/pipewire ${pkgdir}/usr/bin/${_f}
        ln -sf pipewire ${pkgdir}/usr/bin/${_f}
    done

    _pick lib ${pkgdir}/usr/include/{pipewire-0.3,spa-0.2}
    _pick lib ${pkgdir}/usr/lib64/spa-0.2/libspa.so*
    _pick lib ${pkgdir}/usr/lib64/libpipewire-0.3.so*
    _pick lib ${pkgdir}/usr/lib64/pkgconfig/lib{pipewire-0.3,spa-0.2}.pc

    _pick acp ${pkgdir}/usr/lib/udev
    _pick acp ${pkgdir}/usr/share/alsa-card-profile

    _pick docs ${pkgdir}/usr/share/doc

    _pick libcamera ${pkgdir}/usr/lib64/spa-0.2/libcamera

    _pick audio ${pkgdir}/usr/bin/pipewire-{aes67,avb}
    _pick audio ${pkgdir}/usr/bin/pw-{cat,loopback,mididump}
    _pick audio ${pkgdir}/usr/bin/pw-{dsd,enc,midi,}play
    _pick audio ${pkgdir}/usr/bin/pw-{midi,}record
    _pick audio ${pkgdir}/usr/bin/spa-{acp-tool,resample}
    _pick audio ${pkgdir}/usr/lib64/alsa-lib
    _pick audio ${pkgdir}/usr/lib64/pipewire-0.3/libpipewire-module-avb.so
    _pick audio ${pkgdir}/usr/lib64/pipewire-0.3/libpipewire-module-echo-cancel.so
    _pick audio ${pkgdir}/usr/lib64/pipewire-0.3/libpipewire-module-fallback-sink.so
    _pick audio ${pkgdir}/usr/lib64/pipewire-0.3/libpipewire-module-filter-chain*.so
    _pick audio ${pkgdir}/usr/lib64/pipewire-0.3/libpipewire-module-loopback.so
    _pick audio ${pkgdir}/usr/lib64/pipewire-0.3/libpipewire-module-netjack2*.so
    _pick audio ${pkgdir}/usr/lib64/pipewire-0.3/libpipewire-module-parametric-equalizer.so
    _pick audio ${pkgdir}/usr/lib64/pipewire-0.3/libpipewire-module-pipe-tunnel.so
    _pick audio ${pkgdir}/usr/lib64/pipewire-0.3/libpipewire-module-protocol-simple.so
    _pick audio ${pkgdir}/usr/lib64/pipewire-0.3/libpipewire-module-rtp-{sap,sink,source}.so
    _pick audio ${pkgdir}/usr/lib64/pipewire-0.3/libpipewire-module-vban*.so
    _pick audio ${pkgdir}/usr/lib64/spa-0.2/{aec,alsa,audio*,avb,bluez5,filter-graph}
    _pick audio ${pkgdir}/usr/lib/systemd/user/filter-chain.service
    _pick audio ${pkgdir}/usr/share/alsa
    _pick audio ${pkgdir}/usr/share/man/man1/pw-{cat,loopback,mididump}.1
    _pick audio ${pkgdir}/usr/share/man/man1/spa-{acp-tool,resample}.1
    _pick audio ${pkgdir}/usr/share/man/man5/pipewire-filter-chain.conf.5
    _pick audio ${pkgdir}/usr/share/man/man7/libpipewire-module-avb.7
    _pick audio ${pkgdir}/usr/share/man/man7/libpipewire-module-echo-cancel.7
    _pick audio ${pkgdir}/usr/share/man/man7/libpipewire-module-fallback-sink.7
    _pick audio ${pkgdir}/usr/share/man/man7/libpipewire-module-filter-chain*.7
    _pick audio ${pkgdir}/usr/share/man/man7/libpipewire-module-loopback.7
    _pick audio ${pkgdir}/usr/share/man/man7/libpipewire-module-netjack2*.7
    _pick audio ${pkgdir}/usr/share/man/man7/libpipewire-module-parametric-equalizer.7
    _pick audio ${pkgdir}/usr/share/man/man7/libpipewire-module-pipe-tunnel.7
    _pick audio ${pkgdir}/usr/share/man/man7/libpipewire-module-protocol-simple.7
    _pick audio ${pkgdir}/usr/share/man/man7/libpipewire-module-rtp-{sap,sink,source}.7
    _pick audio ${pkgdir}/usr/share/man/man7/libpipewire-module-vban*.7
    _pick audio ${pkgdir}/usr/share/pipewire/filter-chain*
    _pick audio ${pkgdir}/usr/share/pipewire/pipewire-{aes67,avb}.conf
    _pick audio ${pkgdir}/usr/share/spa-0.2/bluez5

    _pick ffado ${pkgdir}/usr/lib64/pipewire-0.3/libpipewire-module-ffado*.so
    _pick ffado ${pkgdir}/usr/share/man/man7/libpipewire-module-ffado-driver.7

    _pick jack-client ${pkgdir}/usr/lib64/pipewire-0.3/libpipewire-module-jack{-tunnel,dbus-detect}.so
    _pick jack-client ${pkgdir}/usr/lib64/spa-0.2/jack
    _pick jack-client ${pkgdir}/usr/share/man/man7/libpipewire-module-jack{-tunnel,dbus-detect}.7

    _pick jack ${pkgdir}/usr/bin/pw-jack
    _pick jack ${pkgdir}/usr/include/jack
    _pick jack ${pkgdir}/usr/lib64/libjack*
    _pick jack ${pkgdir}/usr/lib64/pkgconfig/jack*.pc
    _pick jack ${pkgdir}/usr/share/man/man1/pw-jack.1
    _pick jack ${pkgdir}/usr/share/man/man5/pipewire-jack.conf.5
    _pick jack ${pkgdir}/usr/share/pipewire/jack.conf

    _pick pulse ${pkgdir}/usr/bin/pipewire-pulse
    _pick pulse ${pkgdir}/usr/lib64/pipewire-0.3/libpipewire-module-protocol-pulse.so
    _pick pulse ${pkgdir}/usr/lib64/pipewire-0.3/libpipewire-module-pulse-tunnel.so
    _pick pulse ${pkgdir}/usr/lib/systemd/user/pipewire-pulse.*
    # _pick pulse ${pkgdir}/usr/share/glib-2.0/schemas/org.freedesktop.pulseaudio.gschema.xml
    _pick pulse ${pkgdir}/usr/share/man/man1/pipewire-pulse.1
    _pick pulse ${pkgdir}/usr/share/man/man5/pipewire-pulse.conf.5
    _pick pulse ${pkgdir}/usr/share/man/man7/libpipewire-module-{protocol-pulse,pulse-tunnel}.7
    _pick pulse ${pkgdir}/usr/share/man/man7/pipewire-pulse*.7
    _pick pulse ${pkgdir}/usr/share/pipewire/pipewire-pulse.conf

    _pick roc ${pkgdir}/usr/lib64/pipewire-0.3/libpipewire-module-roc*.so
    _pick roc ${pkgdir}/usr/share/man/man7/libpipewire-module-roc-{sink,source}.7

    _pick gst ${pkgdir}/usr/lib64/gstreamer-1.0

    _pick zeroconf ${pkgdir}/usr/lib64/pipewire-0.3/libpipewire-module-{raop,zeroconf}-*.so
    _pick zeroconf ${pkgdir}/usr/lib64/pipewire-0.3/libpipewire-module-rtp-session.so
    _pick zeroconf ${pkgdir}/usr/lib64/pipewire-0.3/libpipewire-module-snapcast-discover.so
    _pick zeroconf ${pkgdir}/usr/share/man/man7/libpipewire-module-{raop,zeroconf}-*.7
    _pick zeroconf ${pkgdir}/usr/share/man/man7/libpipewire-module-rtp-session.7
    _pick zeroconf ${pkgdir}/usr/share/man/man7/libpipewire-module-snapcast-discover.7


    _pick v4l2 ${pkgdir}/usr/bin/pw-v4l2
    _pick v4l2 ${pkgdir}/usr/lib64/pipewire-0.3/v4l2
    _pick v4l2 ${pkgdir}/usr/share/man/man1/pw-v4l2.1

    _pick x11-bell ${pkgdir}/usr/lib64/pipewire-0.3/libpipewire-module-x11-bell.so
    _pick x11-bell ${pkgdir}/usr/share/man/man7/libpipewire-module-x11-bell.7

    # directories for overrides
    mkdir -p ${pkgdir}/etc/pipewire/{client-rt,client,minimal,pipewire}.conf.d
}

package_libpipewire() {
    pkgdesc+=" - client library"
    depends=(
        'glibc'
        'gcc-libs'
    )

    mv lib/* ${pkgdir}
}

package_alsa-card-profiles() {
    pkgdesc+=" - ALSA card profiles"
    license=('LGPL-2.1-or-later')

    mv acp/* ${pkgdir}
}

package_pipewire-docs() {
    pkgdesc+=" - documentation"

    mv docs/* ${pkgdir}
}

package_pipewire-libcamera() {
    pkgdesc+=" - Libcamera support"
    depends=(
        'gcc-libs'
        'glibc'
        'libcamera'
        'pipewire'
    )

    mv libcamera/* ${pkgdir}
}

package_pipewire-audio() {
    pkgdesc+=" - Audio support"
    depends=(
        'alsa-card-profiles'
        'alsa-lib'
        'bluez'
        'dbus'
        'gcc-libs'
        'glib2'
        'glibc'
        'libebur128'
        'libfdk-aac'
        'libfreeaptx'
        'liblc3'
        'libldac'
        'libmysofa'
        "libpipewire=${pkgver}-${pkgrel}"
        'libsndfile'
        'libusb'
        'lilv'
        'opus'
        "pipewire=${pkgver}-${pkgrel}"
        'sbc'
        'systemd-libs'
        'webrtc-audio-processing-1'
    )

    mv audio/* ${pkgdir}

    mkdir -p ${pkgdir}/etc/alsa/conf.d
    
    ln -st ${pkgdir}/etc/alsa/conf.d /usr/share/alsa/alsa.conf.d/50-pipewire.conf
}

package_pipewire-alsa() {
    pkgdesc+=" - ALSA configuration"
    depends=(
        "pipewire-audio=${pkgver}-${pkgrel}"
        "pipewire=${pkgver}-${pkgrel}"
        'pipewire-session-manager'
    )

    mkdir -p ${pkgdir}/etc/alsa/conf.d
    ln -st ${pkgdir}/etc/alsa/conf.d /usr/share/alsa/alsa.conf.d/99-pipewire-default.conf

    install -Dm644 /dev/null ${pkgdir}/usr/share/pipewire/media-session.d/with-alsa
}

package_pipewire-ffado() {
    pkgdesc+=" - FireWire support"
    depends=(
        'glibc'
        'libffado'
        "libpipewire=${pkgver}-${pkgrel}"
        "pipewire=${pkgver}-${pkgrel}"
        "pipewire-audio=${pkgver}-${pkgrel}"

    )

    mv ffado/* ${pkgdir}
}

package_pipewire-jack-client() {
    pkgdesc+=" - PipeWire as JACK client"
    depends=(
        'dbus'
        'gcc-libs'
        'glibc'
        'jack2'
        "libpipewire=${pkgver}-${pkgrel}"
        "pipewire=${pkgver}-${pkgrel}"
        "pipewire-audio=${pkgver}-${pkgrel}"
        'pipewire-jack'
    )

    mv jack-client/* ${pkgdir}
}

package_pipewire-jack() {
    pkgdesc+=" - JACK replacement"
    license+=(
        # libjackserver
        'GPL-2.0-only'
        'LGPL-2.1-or-later'
    )
    depends=(
        'bash'
        'glibc'
        "libpipewire=${pkgver}-${pkgrel}"
        "pipewire=${pkgver}-${pkgrel}"
        "pipewire-audio=${pkgver}-${pkgrel}"
        'pipewire-session-manager'

    )

    mv jack/* ${pkgdir}

    install -Dm644 /dev/null ${pkgdir}/usr/share/pipewire/media-session.d/with-jack

    # directories for overrides
    mkdir -p ${pkgdir}/etc/pipewire/jack.conf.d
}

package_pipewire-pulse() {
    pkgdesc+=" - PulseAudio replacement"
    depends=(
        'avahi'
        'dbus'
        'dconf'
        'gcc-libs'
        'glib2'
        'glibc'
        "libpipewire=${pkgver}-${pkgrel}"
        'libpulse'
        "pipewire=${pkgver}-${pkgrel}"
        "pipewire-audio=${pkgver}-${pkgrel}"
        'pipewire-session-manager'
        'systemd-libs'

    )
    install=pipewire-pulse.install

    mv pulse/* ${pkgdir}

    # directory for overrides
    mkdir -p ${pkgdir}/etc/pipewire/pipewire-pulse.conf.d

    install -Dm644 /dev/null ${pkgdir}/usr/share/pipewire/media-session.d/with-pulseaudio
}

package_pipewire-roc() {
    pkgdesc+=" - ROC streaming support"
    depends=(
        'gcc-libs'
        'glibc'
        "libpipewire=${pkgver}-${pkgrel}"
        "pipewire=${pkgver}-${pkgrel}"
        "pipewire-audio=${pkgver}-${pkgrel}"

    )

    mv roc/* ${pkgdir}
}

package_gst-plugin-pipewire() {
    pkgdesc="Multimedia graph framework - pipewire plugin"
    depends=(
        'gcc-libs'
        'glib2'
        'glibc'
        'gst-plugins-base-libs'
        'gstreamer'
        "libpipewire=${pkgver}-${pkgrel}"
        "pipewire=${pkgver}-${pkgrel}"
        "pipewire-audio=${pkgver}-${pkgrel}"
        'pipewire-session-manager'
    )

    mv gst/* ${pkgdir}
}

package_pipewire-zeroconf() {
    pkgdesc+=" - Zeroconf support"
    depends=(
        'avahi'
        'gcc-libs'
        'glibc'
        "libpipewire=${pkgver}-${pkgrel}"
        'openssl'
        'opus'
        "pipewire=${pkgver}-${pkgrel}"
        "pipewire-audio=${pkgver}-${pkgrel}"
    )

    mv zeroconf/* ${pkgdir}
}

package_pipewire-v4l2() {
    pkgdesc+=" - V4L2 interceptor"
    depends=(
        'bash'
        'glibc'
        "libpipewire=${pkgver}-${pkgrel}"
        "pipewire=${pkgver}-${pkgrel}"
        'pipewire-session-manager'
    )

    mv v4l2/* ${pkgdir}
}

package_pipewire-x11-bell() {
    pkgdesc+=" - X11 bell"
    depends=(
        'glibc'
        'libcanberra'
        "libpipewire=${pkgver}-${pkgrel}"
        'libx11'
        'libxfixes'
        "pipewire=${pkgver}-${pkgrel}"
        "pipewire-audio=${pkgver}-${pkgrel}"
    )

    mv x11-bell/* ${pkgdir}
}

package_pipewire-session-manager() {
    pkgdesc="Session manager for PipeWire (default provider)"
    license=('CC0-1.0')
    depends=('wireplumber')
}

package_pulse-native-provider() {
    pkgdesc="PulseAudio sound server (default provider)"
    license=('CC0-1.0')
    depends=('pipewire-pulse')
}
