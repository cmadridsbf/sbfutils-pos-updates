# SBFUtils POS Releases

Repositorio público usado para publicar releases de actualización automática de SBFUtils POS.
Los instaladores se publican como assets de GitHub Releases.

9. Flujo para publicar una nueva versión

Cuando hagas un fix o mejora:

cd ~/Documentos/electron/unico-punto-de-venta
npm version patch
npm run build
npm run build:linux

Luego publicas al repo de releases:

gh release create v1.0.1 \
 "release/SBFUtils POS-1.0.1-x86_64.AppImage" \
 "release/SBFUtils POS-1.0.1-amd64.deb" \
 "release/latest-linux.yml" \
 --repo sbfcorp/sbfutils-pos-updates \
 --title "SBFUtils POS v1.0.1" \
 --notes "Correcciones y mejoras."

O si el release ya existe:

gh release upload v1.0.1 \
 "release/SBFUtils POS-1.0.1-x86_64.AppImage" \
 "release/SBFUtils POS-1.0.1-amd64.deb" \
 "release/latest-linux.yml" \
 --repo sbfcorp/sbfutils-pos-updates \
 --clobber
