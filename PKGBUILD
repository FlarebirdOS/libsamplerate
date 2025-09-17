pkgname=libsamplerate
pkgver=0.2.2
pkgrel=1
pkgdesc="An audio sample rate conversion library"
arch=('x86_64')
url="https://libsndfile.github.io/libsamplerate"
license=('BSD-2-Clause')
depends=('glibc')
makedepends=(
    'alsa-lib'
    'libsndfile'
    'fftw'
)
source=(https://github.com/libsndfile/libsamplerate/releases/download/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(3258da280511d24b49d6b08615bbe824d0cacc9842b0e4caf11c52cf2b043893)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        --docdir=/usr/share/doc/${pkgname}-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
