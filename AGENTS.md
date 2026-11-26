# AGENTS.md

Instrucciones para cualquier agente (o persona) que gestione una release en
este repositorio. Este repo es **solo distribución pública**: información de
la app, ejemplos de listas y releases verificables. El código fuente vive en
un repositorio privado aparte; aquí no se publican fuentes, claves, perfiles
de firma ni credenciales.

## Checklist al publicar una release nueva

Desde 2026-09-09 este paso está automatizado por
`Tooling/distribution/publish-release.sh` en el repositorio de código (privado).
No lo dupliques a mano salvo que ese script falle y necesites recuperar el
proceso manual descrito más abajo.

1. En el repositorio de código: construir el IPA sin firmar de iOS y tvOS
   (misma versión/build en ambos) con `Tooling/distribution/build-ios-ipa.sh`
   / `build-tvos-ipa.sh`, la app de Mac (ZIP) con
   `build-macos-app.sh` y los APKs de Android
   con `build-android-apk.sh`.
2. En el repositorio de código: `Tooling/distribution/publish-release.sh
   --check` y, si todo va bien, `Tooling/distribution/publish-release.sh` sin
   flags. Ese script (ejecutándose desde el checkout del código, con este
   repositorio como `PUBLIC_REPO_DIR` — por defecto la ruta hermana
   `../InputStreamPlayer`):
   - crea la release `vX.Y.Z` en GitHub con los IPAs + `.sha256` de iOS y tvOS,
     el ZIP de macOS y los APKs + `.sha256` de Android (arm64, armv7 y
     universal) si están en `dist/`;
   - ejecuta aquí mismo `sidestore/update-source.sh`, y si `apps.json` cambió,
     hace commit y `push` en este repositorio y fuerza un rebuild de Pages.
   - Exige que **este** repositorio esté en `main`, limpio y sincronizado con
     `origin/main` antes de tocarlo — si tienes cambios locales aquí,
     confírmalos o descártalos antes de ejecutarlo.
3. Comprobar que GitHub Pages sirve el JSON actualizado:
   `https://jopsis.github.io/InputStreamPlayer/sidestore/apps.json` (puede
   tardar uno o dos minutos en desplegarse tras el push). La URL pública que
   se documenta es la del dominio, `https://isplayer.joplabs.app/sidestore/apps.json`,
   que redirige (302) a esa.
4. Si cambia el `IPHONEOS_DEPLOYMENT_TARGET` del proyecto Xcode, actualizar la
   variable `min_os_version` en `sidestore/update-source.sh` a la vez.
5. **Revisar la documentación pública** si la release cambia algo que se ve
   desde fuera, en español y en inglés a la vez:
   - una función nueva o retirada → «What it does» en `README.md` (inglés, por defecto) y `README_es.md` (viñeta corta; el detalle va en la web, `Web/` del repo de código);
   - un formato o campo de lista nuevo → `docs/formatos-de-listas*.md` (inglés por defecto; el español lleva `_es`) y, si
     ayuda, un ejemplo en `samples/` (comprobar que la app lo carga);
   - artefactos, nombres de fichero o instalación → `docs/releases*.md` y el
     README;
   - un servicio externo nuevo, o datos que salen del aparato →
     `privacidad.md` (las dos mitades) y su fecha.
   Los enlaces a releases van siempre absolutos
   (`https://github.com/jopsis/InputStreamPlayer/releases` o `…/releases/latest`):
   GitHub resuelve mal los relativos desde el README y desde `docs/`.

### Recuperación manual (si `publish-release.sh` no está disponible)

```sh
sidestore/update-source.sh
git add sidestore/apps.json
git commit -m "sidestore: actualiza apps.json para vX.Y.Z"
git push
```

`sidestore/update-source.sh` lee las releases ya publicadas con `gh` (requiere
estar autenticado) y regenera `sidestore/apps.json` con la versión, tamaño,
sha256 y fecha reales de cada release que tenga un IPA de iOS sin firmar
adjunto — pero **no crea la release por sí solo**: si el IPA/`.sha256` no
están subidos a mano en GitHub → Releases primero, no hay nada que leer.
**Sin ejecutar este script tras publicar una release, SideStore no verá la
versión nueva** aunque ya esté en GitHub — el source es un fichero estático,
no consulta la API de GitHub en directo.

## Dónde vive cada cosa

| Ruta | Contenido |
|---|---|
| `sidestore/apps.json` | Source AltStore/SideStore, generado — no editar a mano |
| `sidestore/update-source.sh` | Script que regenera `apps.json` desde `gh release list` |
| `sidestore/index.html` | Página del source para FlareStore y SideStore, con el botón "Add to SideStore" (servida por GitHub Pages) |
| `docs/releases.md` (inglés), `docs/releases_es.md` | Instrucciones de verificación/instalación para humanos |
| `docs/atajos-mac.md` (inglés), `docs/atajos-mac_es.md` | Atajos de teclado y ratón de la app de Mac |
| `docs/formatos-de-listas.md` (inglés), `docs/formatos-de-listas_es.md` | Referencia de los formatos de lista (M3U, JSON, catálogos, guía, catchup) |
| `samples/` | Listas de ejemplo; `catalogo-vod.json` es el catálogo de películas y series |
| `privacidad.md` | Política de privacidad (español e inglés en el mismo fichero) |
| `README.md` (inglés, por defecto), `README_es.md` | Punto de entrada público (breve: descargas, FlareStore/SideStore, formatos); sin capturas, que viven en la web |

## Formato del source

Sigue el esquema oficial de AltStore (`name`, `identifier`, `apps[]` con
`versions[]`; ver <https://faq.altstore.io/altstore-pal/sources> y
<https://docs.sidestore.io/docs/advanced/app-sources>). Solo se lista la app
**iOS** (`bundleIdentifier: com.InputStreamPlayer`): tvOS no se instala vía
SideStore, así que su IPA no entra en `apps.json` aunque sí se publique en la
release de GitHub.

## Qué no hacer

- No editar `sidestore/apps.json` a mano: se pierde en la siguiente ejecución
  del script y puede desincronizarse de las releases reales.
- No añadir una versión al source que no tenga ya su release publicada (con
  IPA + `.sha256`) en GitHub: el script solo puede leer lo que existe.
- No prometer compatibilidad FairPlay/Widevine/PlayReady ni instalación fuera
  de SideStore/LiveContainer (iPhone/iPad) y la app de Mac (Apple Silicon,
  sin notarizar) en la documentación pública: no es el alcance de este
  proyecto (ver el repositorio de código para el detalle DRM).
- No meter el ZIP `InputStreamPlayer-macOS-*` en el source de SideStore: no es
  para iPhone. `update-source.sh` solo recoge `InputStreamPlayer-iOS-*-unsigned.ipa`,
  y el nombre del de Mac lo evita a propósito.
