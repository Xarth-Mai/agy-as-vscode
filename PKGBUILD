# Maintainer: lzzz <lzzz[at]gemini[dot]com>
pkgname=antigravity-as-vscode
pkgver=1.0.0
pkgrel=1
pkgdesc="VS Code compatibility layer for Antigravity IDE (provides code binary redirect and desktop/URL association)"
arch=('any')
license=('MIT')
depends=('antigravity-ide')
provides=('code' 'vscode' 'visual-studio-code-bin')
conflicts=('code' 'visual-studio-code-bin' 'vscodium' 'vscodium-bin')
source=('code.desktop'
        'code-url-handler.desktop')
sha256sums=('SKIP'
            'SKIP')

package() {
  # Install binary symlink
  install -d "${pkgdir}/usr/bin"
  ln -sf /usr/bin/antigravity-ide "${pkgdir}/usr/bin/code"

  # Install desktop files
  install -d "${pkgdir}/usr/share/applications"
  install -m644 "${srcdir}/code.desktop" "${pkgdir}/usr/share/applications/code.desktop"
  install -m644 "${srcdir}/code-url-handler.desktop" "${pkgdir}/usr/share/applications/code-url-handler.desktop"
}
