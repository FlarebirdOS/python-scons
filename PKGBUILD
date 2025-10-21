pkgname=python-scons
pkgver=4.10.0
pkgrel=2
pkgdesc="Extensible Python-based build utility"
arch=('x86_64')
url="https://scons.org"
license=('MIT')
depends=('python')
makedepends=(
    'git'
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(git+ssh://git@github.com/scons/${pkgname#*-}.git#tag=${pkgver}
    https://downloads.sourceforge.net/project/scons/scons/${pkgver}/SCons-${pkgver}.tar.gz)
sha256sums=(9c0a1dded8a6ea5fe746a56b41b55b8f7fae3430dea2e15c9515b791de5ae5be
    61e2fc42e0e2c750105d61f26cc1dfebcae9f4103d3dc0e9aeb373016b0d208c)

build() {
    cd ${pkgname#*-}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}

    python3 -m installer -d ${pkgdir} dist/*.whl

    install -vDm 644 {{CHANGES,RELEASE}.txt,README.rst} -t ${pkgdir}/usr/share/doc/${pkgname#*-}

    # remove docbook dirs
    find ${pkgdir} -name 'docbook' -type d -exec rm -frv {} +

}
