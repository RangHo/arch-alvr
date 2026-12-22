# Maintainer: m00nw4tch3r <m00nwtchr at duck dot com>
# Maintainer: PLYSHKA <koraser at keemail dot me>

pkgname=alvr
pkgver=20.14.1
pkgrel=5
pkgdesc="Experimental Linux version of ALVR. Stream VR games from your PC to your headset via Wi-Fi."
arch=('x86_64')
url="https://github.com/alvr-org/ALVR"
license=('MIT')
depends=('glibc' 'gcc-libs' 'libx11' 'bzip2' 'vulkan-icd-loader' 'libunwind' 'libdrm' 'x264' 'libva.so' 'libva-drm.so' 'bash' 'hicolor-icon-theme' 'libpipewire' 'alsa-lib')
makedepends=('git' 'cargo' 'clang' 'imagemagick' 'vulkan-headers' 'libxrandr' 'nasm' 'unzip' 'patchelf')
provides=("${pkgname}")
conflicts=("${pkgname}")
source=("${pkgname}"::"git+https://github.com/alvr-org/ALVR.git#tag=v$pkgver"
		"git+https://github.com/ValveSoftware/openvr.git"
		"ashpd-0.8.2.patch"
		"openssl-4.patch"
		"pipewire-0.9.patch"
)
md5sums=('d5b0186e8f872520d1820e8452635568'
         'SKIP'
         '136c8036918cfd55fbb7f9f8d1557833'
         '8bbca7f7948b000b9ebf8a6552798f8d'
         'baf09c677ee6f4658da9668421e1813c')
options=('!lto')

export CARGO_PROFILE_RELEASE_LTO=true

export RUSTUP_TOOLCHAIN=stable
export CARGO_TARGET_DIR=target

prepare() {
	cd "$srcdir/${pkgname}"

	git submodule init
	git config submodule.openvr.url "$srcdir/openvr"
	git -c protocol.file.allow=always submodule update

	sed -i 's:../../../lib64/libalvr_vulkan_layer.so:libalvr_vulkan_layer.so:' alvr/vulkan_layer/layer/alvr_x86_64.json

	# ashpd 0.8.1 fails to build with newer rustc; use 0.8.2
	patch -Np1 -i "$srcdir/ashpd-0.8.2.patch"
	# openssl-sys 0.9.106 does not support OpenSSL 4
	patch -Np1 -i "$srcdir/openssl-4.patch"
	# libspa-sys 0.8 generates broken bindings for PipeWire 1.6; backport pipewire 0.9
	patch -Np1 -i "$srcdir/pipewire-0.9.patch"

	cargo fetch --locked --target "$CARCH-unknown-linux-gnu"
}

build() {
	cd "$srcdir/${pkgname}"

	export ALVR_ROOT_DIR=/usr
	export ALVR_LIBRARIES_DIR="$ALVR_ROOT_DIR/lib"
	export ALVR_OPENVR_DRIVER_ROOT_DIR="$ALVR_LIBRARIES_DIR/steamvr/alvr/"
	export ALVR_VRCOMPOSITOR_WRAPPER_DIR="$ALVR_LIBRARIES_DIR/alvr/"
	export FIREWALL_SCRIPT_DIR="$ALVR_ROOT_DIR/share/alvr/"

	cargo run --release --frozen -p alvr_xtask -- prepare-deps --platform linux --no-nvidia

	cargo build \
		--frozen \
		--release \
		-p alvr_server_openvr \
		-p alvr_dashboard \
		-p alvr_vulkan_layer \
		-p alvr_vrcompositor_wrapper

	for res in 16x16 32x32 48x48 64x64 128x128 256x256; do
		mkdir -p "icons/hicolor/${res}/apps/"
		magick 'alvr/dashboard/resources/dashboard.ico' -thumbnail "${res}" -alpha on -background none -flatten "./icons/hicolor/${res}/apps/alvr.png"
	done
}

package() {
	cd "$srcdir/${pkgname}"
	install -Dm644 LICENSE -t "$pkgdir/usr/share/licenses/$pkgname/"
	install -Dm755 target/release/alvr_dashboard -t "$pkgdir/usr/bin/"

	# vrcompositor wrapper
	install -Dm755 target/release/alvr_vrcompositor_wrapper "$pkgdir/usr/lib/alvr/vrcompositor-wrapper"
	# the shim's build.rs writes to $OUT_DIR/../../.., which is target/release/build
	# with newer cargo's build-dir layout
	local shim=target/release/alvr_drm_lease_shim.so
	[[ -f $shim ]] || shim=target/release/build/alvr_drm_lease_shim.so
	install -Dm644 "$shim" "$pkgdir/usr/lib/alvr/alvr_drm_lease_shim.so"

	# OpenVR Driver
	install -Dm644 target/release/libalvr_server_openvr.so "$pkgdir/usr/lib/steamvr/alvr/bin/linux64/driver_alvr_server.so"
	# drop the build-tree RUNPATH to the (statically linked) ffmpeg build dir
	patchelf --remove-rpath "$pkgdir/usr/lib/steamvr/alvr/bin/linux64/driver_alvr_server.so"
	install -Dm644 alvr/xtask/resources/driver.vrdrivermanifest -t "$pkgdir/usr/lib/steamvr/alvr/"

	# Vulkan Layer
	install -Dm644 target/release/libalvr_vulkan_layer.so -t "$pkgdir/usr/lib/"
	install -Dm644 alvr/vulkan_layer/layer/alvr_x86_64.json -t "$pkgdir/usr/share/vulkan/explicit_layer.d/"

	# Desktop
	install -Dm644 "alvr/xtask/resources/$pkgname.desktop" -t "$pkgdir/usr/share/applications"

	# Icons
	install -d $pkgdir/usr/share/icons/hicolor/{16x16,32x32,48x48,64x64,128x128,256x256}/apps/
	cp -ar icons/* $pkgdir/usr/share/icons/

	# Firewall
	install -Dm644 alvr/xtask/firewall/ufw-alvr -t "$pkgdir/etc/ufw/applications.d/"

	install -Dm755 alvr/xtask/firewall/alvr_fw_config.sh -t "$pkgdir/usr/share/alvr/"
}
