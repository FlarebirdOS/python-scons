pkgname=python-scons
pkgver=4.9.1
pkgrel=1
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
sha256sums=(d2320fe74bef246d0f00655549a126c4f700eceda3f9d72073f4edd4eb1f1abd
    e2d78aa56e4646e5dbaf50c0758c6d1e4b0418464d8d6d07a09beb6cf257538f)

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
