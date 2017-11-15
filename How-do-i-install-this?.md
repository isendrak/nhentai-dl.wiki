## For Windows:
* Build with configuration set to "Release".
* Compile "NHentai-DL.nsi" with the NSIS compiler.
* Run "dist\NHentai-DL-<version>-setup.exe
* "Magic happens here" ;)
* Done.

## For "Linux":
* Use the "traditional" make, [sudo] make install procedure (no ./configure here).
* Done.

## For "Arch Linux":
* Create a file called "PKGBUILD" in some (preferably empty) directory.
* Copy&paste the following in the besaid file:
`pkgver=0.1.0.0
pkgrel=1
pkgdesc='nhentai-dl is a rather simple commandline downloader for nhentai.net and several other gallery sites (primarily Hentai/Porn ;) '
arch=('i686' 'x86_64')
url=''
license=('CC-BY-4.0')
depends=('mono')
makedepends=('mono' 'msbuild-15-bin')
provides=('nhentai-dl')
replaces=('nhentai-dl')
conflicts=()
options=('!libtool')
source=('git+https://github.com/isendrak/nhentai-dl.git')
sha256sums=('SKIP')
PKGEXT='.pkg.tar.gz'

build() {
	make -C nhentai-dl
}

package() {
	make -C nhentai-dl install DESTDIR=${pkgdir} PREFIX=/usr/
}
`
* Run the command "makepkg".
* Run [sudo] pacman -U <package filename>
* Done.

For any other OS:
* Dunno... If it's Unix-like (or somewhat Linuxish), the steps for "Linux" MAY work...