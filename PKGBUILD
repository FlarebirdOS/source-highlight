pkgname=source-highlight
pkgver=3.1.9
pkgrel=1
pkgdesc="Convert source code to syntax highlighted document"
arch=('x86_64')
url="https://www.gnu.org/software/src-highlite/"
license=('GPL-3.0-or-later')
depends=(
    'bash'
    'boost-libs'
)
makedepends=(
    'ctags'
    'boost'
)
source=(https://ftp.gnu.org/gnu/src-highlite/${pkgname}-${pkgver}.tar.gz
    source-highlight-gcc11.patch)
sha256sums=(3a7fd28378cb5416f8de2c9e77196ec915145d44e30ff4e0ee8beb3fe6211c91
    7dbbdb7a1363d650aee75337f1204761754d9ad82a7c873c3f8b3f0ba07e814d)

prepare() {
    cd ${pkgname}-${pkgver}

    # Fix build with GCC 11
    patch -p1 < ${srcdir}/source-highlight-gcc11.patch

    sed -i 's/lesspipe/lesspipe.sh/' src/src-hilite-lesspipe.sh.in
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --sysconfdir=/etc \
        --with-bash-completion=/usr/share/bash-completion/completions
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} bash_completiondir=/usr/share/bash-completion/completions install

    # PKGBUILD syntax highlighting
    echo -e "\npkgbuild = sh.lang" >> ${pkgdir}/usr/share/${pkgname}/lang.map
}
