<!-- Latest release: Release 0.4.2 (Ver. 0.4.2) -->
# NOVA VR Overlay

The people of your Discord voice channel inside VR: avatar, name, a green ring while they speak and the mute /
deafen icons, like Discord's own overlay, in any OpenXR game that uses D3D11 or D3D12 (DCS World, MSFS...).
It does not use BetterDiscord and does not modify Discord: it talks to the official Discord app on your PC.

## Download and install
Click **Releases** on the right, or get the files in this repository:
- **`Nova_VR_Overlay_Setup_0.4.2.exe`**: the installer (recommended). It asks for administrator rights because the
  VR layer is registered for every user (games started as administrator read only that one). It installs to
  `C:\Program Files\NOVA VR Overlay` (you can choose another folder) and can start the program at the end.
- **`Nova_VR_Overlay_0.4.2.zip`**: the same files without installer, with PowerShell scripts to register the layer.

Windows may show a SmartScreen warning the first time, because the program is not code-signed: choose
"More info" > "Run anyway". The program tells you when a new version is published (Start-up > Updates) and can
download and install it for you.

## First steps
1. Open **NOVA VR Overlay settings** (Start menu). The engine runs in the notification area (the shield icon).
2. **Discord account**: the guide walks you through creating your own Discord application (free, two minutes) and
   pasting its Client ID and Client Secret. Discord only lets an application read voice channels for its owner,
   which is why everyone creates their own. Discord then asks you once to authorize it.
3. Join a voice channel and start your VR game: the panel appears. **Position** and **Appearance** change where and
   how it looks, with a live preview; **Bindings** sets the keys or controller buttons to show / hide and move it
   (default: Ctrl+Shift+F9 shows / hides it).
4. **VR layers** lists every OpenXR layer installed on the PC (enable, disable, reorder, remove).

The settings, the Discord login (encrypted for your Windows user) and the log are kept in
`%LOCALAPPDATA%\Nova_VR_Overlay`. The uninstaller (Windows Settings > Apps) removes the layer and asks before
deleting them.

## Files of this release
- SHA-256 of the installer: in `Nova_VR_Overlay_Setup_0.4.2.exe.sha256`
- What changed: [CHANGES.md](CHANGES.md); every release: [RELEASES.md](RELEASES.md)
- Published on 2026-12-08

Created by Pier Paolo for [Nova314](https://nova314.com). Free; if you find it useful you can
[buy me a coffee](https://ko-fi.com/pierpaolobirdi).

---

# NOVA VR Overlay (Español)

La gente de tu canal de voz de Discord dentro de la VR: avatar, nombre, un aro verde mientras hablan y los iconos de
micrófono / auriculares silenciados, como el overlay del propio Discord, en cualquier juego OpenXR con D3D11 o D3D12
(DCS World, MSFS...). No usa BetterDiscord ni modifica Discord: habla con la aplicación oficial de Discord de tu PC.

## Descargar e instalar
Pulsa **Releases** a la derecha, o descarga los archivos de este repositorio:
- **`Nova_VR_Overlay_Setup_0.4.2.exe`**: el instalador (recomendado). Pide permisos de administrador porque la capa
  VR se registra para todos los usuarios (los juegos que arrancan como administrador solo leen esa). Instala en
  `C:\Program Files\NOVA VR Overlay` (puedes elegir otra carpeta) y puede arrancar el programa al terminar.
- **`Nova_VR_Overlay_0.4.2.zip`**: los mismos archivos sin instalador, con scripts de PowerShell para registrar la capa.

Windows puede mostrar un aviso de SmartScreen la primera vez, porque el programa no está firmado: elige
"Más información" > "Ejecutar de todas formas". El programa te avisa cuando se publica una versión nueva
(Arranque > Actualizaciones) y puede descargarla e instalarla por ti.

## Primeros pasos
1. Abre **Ajustes de NOVA VR Overlay** (menú Inicio). El motor funciona en el área de notificación (el icono del escudo).
2. **Cuenta de Discord**: la guía te lleva paso a paso para crear tu propia aplicación de Discord (gratis, dos
   minutos) y pegar su Client ID y Client Secret. Discord solo deja leer los canales de voz al dueño de la
   aplicación, por eso cada uno crea la suya. Después Discord te pide una vez que la autorices.
3. Entra en un canal de voz y arranca tu juego VR: aparece el panel. **Posición** y **Apariencia** cambian dónde está y
   cómo se ve, con vista previa en directo; **Asignaciones** define las teclas o botones del mando para mostrarlo /
   ocultarlo y moverlo (por defecto: Ctrl+Mayús+F9 lo muestra / oculta).
4. **Capas VR** muestra todas las capas OpenXR instaladas en el PC (activar, desactivar, reordenar, quitar).

Los ajustes, el inicio de sesión de Discord (cifrado para tu usuario de Windows) y el registro se guardan en
`%LOCALAPPDATA%\Nova_VR_Overlay`. El desinstalador (Configuración de Windows > Aplicaciones) quita la capa y pregunta
antes de borrarlos.

## Archivos de esta versión
- SHA-256 del instalador: en `Nova_VR_Overlay_Setup_0.4.2.exe.sha256`
- Qué cambia: [CHANGES.md](CHANGES.md); todas las versiones: [RELEASES.md](RELEASES.md)
- Publicada el 2026-12-08

Creado por Pier Paolo para [Nova314](https://nova314.com). Gratis; si te resulta útil puedes
[invitarme a un café](https://ko-fi.com/pierpaolobirdi).
