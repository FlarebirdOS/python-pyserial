pkgname=python-pyserial
pkgver=3.5
pkgrel=1
pkgdesc="Multiplatform Serial Port Module for Python"
arch=('x86_64')
url="https://github.com/pyserial/pyserial"
license=('custom:PYTHON')
depends=('python')
makedepends=('python-setuptools')
source=(https://github.com/pyserial/pyserial/archive/v${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(81cbbb8147f11cbaefea8bacece25adeffeb2b5503a571e686d4658863fdd6c6)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 setup.py build
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 setup.py install --root=${pkgdir} --skip-build
}
