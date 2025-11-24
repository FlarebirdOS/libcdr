pkgname=libcdr
pkgver=0.1.8
pkgrel=1
pkgdesc="CorelDraw file format importer library for LibreOffice"
arch=('x86_64')
url="https://wiki.documentfoundation.org/DLP/Libraries/libcdr"
license=(
    'MPL-2.0'
    'LicenseRef-libcdr-Public-Domain'
)
depends=(
    'gcc-libs'
    'glibc'
    'icu'
    'lcms2'
    'librevenge'
    'zlib'
)
makedepends=(
    'boost'
    'cppunit'
    'doxygen'
    'libwpg'
)
source=(https://dev-www.libreoffice.org/src/libcdr/${pkgname}-${pkgver}.tar.xz)
sha256sums=(ced677c8300b29c91d3004bb1dddf0b99761bf5544991c26c2ee8f427e87193c)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
