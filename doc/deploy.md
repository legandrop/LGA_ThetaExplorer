# Deploy y release

## Version

`CMakeLists.txt` (`project(ThetaExplorer VERSION x.yy ...)`) guarda la ultima version
PUBLICADA; el primer `vX.YY:` de `docs/ChangeLog.md` es la version EN DESARROLLO, donde se
juntan las entradas hasta el proximo release. El numero sube solo con el bump, que corre Lega al
publicar y vale para Windows y macOS (los dos publican en el mismo release `v<version>`):

```bash
./bump_version.sh          # macOS; en Windows: bump_version.bat
```

Verifica que se este en `main`, al dia con origin, con el changelog y `CMakeLists.txt`
commiteados y con la identidad de `legandrop`; sube `CMakeLists.txt` a la version del changelog
(un salto mayor que `+0.01` se confirma); commitea solo ese archivo y pushea (lista antes los
commits locales que salen en el mismo push); pregunta con una tecla si recompilar la build de
desarrollo (`compilar.bat --no-run` / `./compilar.sh --no-run`: el numero nuevo entra al binario
recien al compilar; si falla, no se sigue a publicar; `--rebuild` / `--no-rebuild` no preguntan);
y ofrece publicar con `./deploy.sh --zip --dmg --publish` o `instalador.bat`. `--check` no escribe:
sale 0 si `CMakeLists.txt` y el changelog
coinciden y el bump esta commiteado. `deploy.sh` e `instalador.bat` lo usan antes de publicar y
con terminal preguntan siempre si publicar; con `--publish`, sin bump cortan. En la Mac la
pregunta la hace `publish_release.sh --decide` (ver el paso 1 abajo); en Windows, el menu de
`instalador.bat` (ver abajo), con el mismo criterio.
El release es uno solo y no importa que plataforma publique primero: la segunda le suma sus
archivos. Las dos tienen que publicar desde el commit del bump, porque el tag `v<version>` apunta
ahi y ninguna lo mueve.

## Windows

`instalador.bat` conserva la version actual de `CMakeLists.txt`; no la incrementa (eso es el
bump).
Requiere el toolchain de `compilar.bat` e Inno Setup 6 (se puede indicar su
`ISCC.exe` con `THETA_ISCC`). No instala herramientas globales automaticamente.

```bat
instalador_local.bat --no-run
```

Compila mediante `compilar.bat --release --no-run`, prepara el runtime de lista
cerrada y valida sus imports con `tools/windows/check_deploy_runtime.ps1`, copia
canonica del Base. Genera el `.iss`, un manifiesto de archivos, el setup
`LGA_ThetaExplorer_Setup_v<version>.exe` y `SHA256SUMS` en
`deploy/windows-v<version>/`. No incluye cache, fuentes, logs ni simbolos de build.
El `.iss` se regenera: se edita `tools/windows/build_installer.ps1`.
`--stage-only` prepara y verifica el paquete sin compilar el setup.

Sin flags, **la publicacion se decide antes de compilar** (el numero queda adentro del
binario): mira el release `v<version>` en GitHub y pregunta una vez, con una tecla y sin
Enter (`choice`; una tecla que no es opcion no hace nada):

- `1` segun el estado: publicar `v<version>` como release nuevo; sumar el setup al release que
  ya creo la Mac; o, si el changelog va adelante, el bump a esa version
  (`tools/bump_version.ps1 -Commit -NoRebuild -NoPublish`: commit + push) y publicarla.
- `2` instalador local, sin subir nada. `3` cancelar, sin compilar.

Si algo impide publicar (gh sin login `legandrop`, identidad o remoto, rama distinta de `main`,
arbol sucio, release en borrador o ilegible) lo dice y ofrece solo `2`/`3`. Con la version ya
publicada para Windows y sin version nueva en el changelog no hay `1`: republicar el mismo
numero deja sin update a quien ya lo tiene. Si lo elegido no pasa la verificacion completa
(bump, HEAD en origin, tag, release) o el bump falla, vuelve a ofrecer `2`/`3`. `choice` lee
tambien una tecla por pipe; sin entrada cancela. Al terminar, solo con consola interactiva,
ofrece instalar y revelar el setup en Explorer (`Y/N`). El modo local no requiere Git/GitHub ni
pregunta por publicar. `--no-run` y `--stage-only` omiten las preguntas y la publicacion.
El destino predeterminado es `C:\Portable\LGA\ThetaExplorer`; los ajustes e
historial siguen en AppData. Al desinstalar se retira la cache propia y se conservan
las fotos descargadas. El cierre por ruta usa el script canonico del Base y alcanza
tambien al auxiliar WPD, que comparte el ejecutable de la app.

Publicar requiere `main` limpio, HEAD publicado, identidad Git y GitHub `legandrop` y el
repo publico correcto. Rechaza un tag de otro commit. Si el release ya existe (lo creo la Mac),
le suma el setup y `SHA256SUMS`; si ya tiene el setup de Windows, no lo reemplaza. Si lo crea
Windows, usa el titulo y las notas de `tools/macos/release.conf` (`RELEASE_TITLE`,
`RELEASE_NOTES`), los mismos que la Mac: el release no cambia segun quien publique primero.
Elegido `1`, publica al terminar sin volver a preguntar (antes repite la verificacion y exige
el mismo commit). Sube el setup y `SHA256SUMS` al mismo repo publico y no
modifica permisos ni el manifiesto de LGA Updates. `instalador.bat --publish` (lo que corre
`bump_version.bat` al ofrecer publicar) no muestra el menu: verifica antes de empaquetar y
publica si el estado lo permite, o corta; no admite `--local`, `--stage-only` ni `--no-run`.

La validacion del empaquetador genera el setup y comprueba sus hashes e insumos;
no ejecuta el setup real ni modifica una instalacion del usuario. La instalacion
y desinstalacion reales se comprueban con el usuario mirando.

## macOS

La app y su ejecutable se llaman `LGA ThetaExplorer`; el nombre corto del menu sigue
siendo `ThetaExplorer`. El ZIP usa `LGA_ThetaExplorer_Mac_v<version>.zip` y el DMG `LGA_ThetaExplorer_v<version>.dmg`.

`./deploy.sh` hace todo en un solo paso. Con terminal pregunta al principio si publicar (por
defecto **no**) y, si no, que armar; despues corre sin frenar. Publicar implica el ZIP y el DMG.

La publicacion la hace `tools/macos/publish_release.sh`, copia IDENTICA de la pieza canonica de
`../LGA_Base_QT_C_Py` (no se modifica aca: el cambio va alla y se vuelve a copiar). Lo propio de
esta app esta en `tools/macos/release.conf`, solo variables: el repo, la version de
`CMakeLists.txt`, el chequeo `./bump_version.sh --check`, el titulo `LGA ThetaExplorer v<version>`
y las notas del release (instalacion en macOS desde el DMG y en Windows con el setup; las usan las
dos plataformas, asi que nombran las dos). Sin What's new ni `SHA256SUMS` de macOS: el
`SHA256SUMS` del release lo sube Windows con su linea sola y sin `--clobber`, asi que si la Mac lo
creara primero, la publicacion de Windows fallaria. Contrato de la pieza:
`../LGA_Base_QT_C_Py/docs/Doc_Deploy_macOS.md` §5.

## Compilacion local y acceso a la camara

`compilar.sh` es el unico motor de compilacion: Debug incremental en `build/` por defecto,
Release en `build-release/` con `--release`. Lanza la app en background; `--no-run` compila
sin lanzar y `--wait` espera hasta que se cierre. Sustituye al antiguo `compilar_dev.sh`.

Tambien firma el bundle de Debug o Release despues de copiar los recursos y
dependencias, incluso si el build es incremental o usa `--no-run`. Usa `LGA Code Signing`
(override `LGA_CODESIGN_IDENTITY`) si existe en el llavero; si no, firma ad-hoc. Verifica la
firma con `codesign --verify --deep --strict` y detiene el script si no valida.

macOS comprueba la identidad de la app antes de conceder acceso a dispositivos extraibles,
incluida la THETA por USB. Un bundle sin firma puede quedar en «Searching for camera» sin
recibir el dispositivo: el servicio del sistema rechaza la conexion antes del callback.
La identidad estable evita que cada build cambie de identidad; el permiso lo concede macOS
al usuario, no el script. La firma local no instala la app ni publica un release.

El release (`deploy.sh`) firma con Developer ID en vez de `LGA Code Signing`: la primera version
asi firmada es otra identidad para macOS, y el permiso de la camara se vuelve a pedir una vez.
Las renovaciones del certificado ya no lo provocan, porque el requisito depende del Team ID.

## Que hace

1. **Version y decision**: la lee de `CMakeLists.txt` (`project(... VERSION ...)`). Sin flags y
   con terminal, `publish_release.sh --decide` mira el release `v<version>` antes de compilar y
   pregunta con una tecla, sin Enter: `1` publicar como release nuevo o sumar macOS al que creo
   Windows; si la version ya tiene los archivos de macOS, o falta el bump, y el changelog va
   adelante, `1` es el bump (`BUMP_CMD` de `tools/macos/release.conf`: sube `CMakeLists.txt`,
   commitea y pushea) y publicar esa version; `2` build local; `3` cancelar sin compilar. Si lo
   elegido no pasa el preflight, ofrece seguir local. Con `--publish` lo dice el preflight de la
   publicacion, y no se compila.
2. **Si se va a publicar, chequea antes de compilar** (`publish_release.sh --preflight`, que junta
   todos los problemas): `gh` con la cuenta `legandrop`, git con su email (176236735), working
   tree limpio, el bump, repo publico, el tag y el release. Si el tag `v<version>` no existe, se
   crea sobre `HEAD`, que tiene que estar en `main` y ser la punta de `origin/main`; si existe (lo
   creo Windows), `HEAD` tiene que ser ese commit. El release no puede ser un borrador ni tener ya
   los archivos de macOS (salvo `--replace`).
3. **Build Release**: `./compilar.sh --release --no-run`, en `build-release/` (arbol
   separado: no toca la cache de desarrollo ni cierra la app de `build/`), universal
   arm64 + x86_64 y con `macdeployqt`.
4. **Bundle**: `ditto` a `deploy/LGA ThetaExplorer.app`, valida que los binarios sean todos
   universales (`tools/macos/validate_universal_macho.sh`) y firma con
   `tools/macos/sign_bundle.sh` (pieza canonica de la Base, copia IDENTICA). Con el
   `Developer ID Application` del llavero firma con hardened runtime, sello de tiempo y de
   adentro hacia afuera, con `resources/macos/Entitlements.plist`: solo
   `com.apple.security.device.camera`, porque la THETA se lee por ImageCaptureCore y macOS lo
   trata como acceso a la camara (sin el entitlement, el pedido se niega sin cartel). Sin
   Developer ID cae a `LGA Code Signing` y despues a ad-hoc (override: `LGA_CODESIGN_IDENTITY`).
   **Notarizacion** (`tools/macos/notarize.sh`, perfil `LGA-notary` del llavero): si hay
   Developer ID y se arma el ZIP o el DMG, primero se notariza y abrocha el `.app` (el ticket
   viaja dentro del ZIP del updater y del DMG); despues se firma y notariza el DMG. Se apaga con
   `--no-notarize` o `LGA_NOTARIZE=0`. Si Apple no notariza (rechazo, envio cortado, sin red), un
   `--publish` corta; un build local instala la app igual, termina con codigo 1 y nombra los archivos
   que quedaron sin notarizar. Detalle: `../LGA_Base_QT_C_Py/docs/Doc_Firma_Apple.md`.
5. **ZIP** (`LGA_ThetaExplorer_Mac_v<version>.zip`): con `ditto`, nunca `zip` (resuelve
   los symlinks de los frameworks de Qt y rompe la firma). Se descomprime y se verifica que
   conserve symlinks y que la firma valide.
6. **DMG** (`LGA_ThetaExplorer_v<version>.dmg`): `create_dmg.sh`, copiado de
   LGA_Calmate. Usa `dmgbuild` vendorizado en `tools/macos/vendor` (Python puro, corre con el
   `python3` de macOS, no instala nada) y el fondo versionado `resources/dmg/dmg_background.tiff`.
   Adentro va un `Read Me.txt` en ingles: si la app va notarizada (`stapler validate`) solo
   dice como instalarla; si no, explica el `sudo xattr -cr`. Al final monta el DMG y verifica el `.DS_Store` (fondo, alias a Applications).
7. **Release** (`publish_release.sh --expect-head <HEAD del preflight>`): vuelve a comprobar
   todo (Windows pudo publicar en el medio), verifica la firma del ZIP exacto que se sube, crea
   el tag anotado `v<version>` si no existe y lo pushea, y crea el release en
   `legandrop/LGA_ThetaExplorer` (el repo publico es el mismo del codigo) o le suma el ZIP y el
   DMG si ya existe. Despues dispara el refresco del manifiesto de `legandrop/LGA_Updates`, que
   es de donde el sitio saca el boton Descargar. Si la publicacion falla, la app se instala igual
   y el script sale con error.
8. **Instalar y abrir**: `tools/macos/install_to_applications.sh` instala en `/Applications` y
   abre esa copia.

## Flags

Sin terminal no pregunta nada y hace solo lo que digan los flags: `--zip`, `--dmg`,
`--publish` (implica `--zip --dmg`), `--no-publish` (ni publica ni pregunta), y con `--publish`:
`--dry-run` (todo menos escribir en GitHub y en el repo), `--replace` (re-publicar sobre un
release que ya tiene los archivos de macOS) y `--yes`, que en esta app no cambia nada: solo saltea el
control de las notas para el usuario (What's new), que Theta no usa. Ademas `--no-install`, `--no-open`,
`--no-open-finder` y `--parallel N`.

## Fondo del DMG

No se regenera en cada deploy. Si cambia el nombre de la app:

```bash
osascript -l JavaScript tools/macos/make_dmg_background.js resources/dmg/dmg_background.tiff \
    "LGA ThetaExplorer" "Drag to install into your Applications folder" "LGA ThetaExplorer"
```

Las placas claras debajo de cada nombre se miden contra el texto: si cambia el nombre del
`Read Me.txt` en `create_dmg.sh`, cambiarlo tambien en el `.js`.

## Manifiesto de LGA Updates

El boton Descargar de la web de LGA sale de `versions.json` de `legandrop/LGA_Updates`. Para que
aparezca, `legandrop/LGA_ThetaExplorer` tiene que estar en `repos.json` de ese repo.
