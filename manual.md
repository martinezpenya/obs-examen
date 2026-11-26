# Manual: configurar OBS para grabar el examen

Este manual te explica cómo dejar OBS listo para grabar tu pantalla durante el examen, con el reloj del sistema y tu nombre siempre visibles. Solo tienes que escribir tu nombre y elegir la carpeta donde se guardará el vídeo. Todo lo demás ya viene configurado.

## Antes de empezar

Necesitas:

- **OBS Studio** instalado. Si no lo tienes, descárgalo gratis desde [obsproject.com](https://obsproject.com/es/download).
- El archivo **`EXAMEN_OBS.zip`** que te habrá pasado tu profesor/a.

**Descomprime el zip** antes de continuar (clic derecho → *Extraer todo* en Windows, doble clic en macOS). Tendrás una carpeta con:

- `Escen_EXAMEN_EPM.json` → la colección de escenas (reloj y nombre)
- `Perf_EXAMEN_EPM` → la carpeta del perfil (ajustes de grabación)

⚠️ No intentes importar directamente desde dentro del zip sin descomprimirlo: OBS no lo encontrará.

---

## Paso 1 — Instalar OBS e importar la plantilla

1. Instala OBS Studio si no lo tienes.
2. Abre OBS. En **macOS**, los menús **Perfil** y **Colección de escenas** están en la barra de menús de arriba del todo de la pantalla, no dentro de la ventana de OBS.
3. Importa el perfil: menú **Perfil → Importar** y selecciona la carpeta **`Perf_EXAMEN_EPM`**. Después, abre otra vez el menú **Perfil** y haz clic en **Perf_EXAMEN_EPM** para activarlo (importar no lo activa).

   ⚠️ Tienes que elegir **exactamente** la carpeta `Perf_EXAMEN_EPM`: la que tiene dentro el archivo `basic.ini`. Si eliges la carpeta que la contiene (la que se creó al descomprimir el zip, por ejemplo `EXAMEN_OBS`), OBS no da ningún error pero no importa nada, y en el menú **Perfil** solo seguirá apareciendo el perfil que ya tenías (normalmente **Sin título**). Si te pasa, repite la importación entrando en la carpeta del zip y seleccionando `Perf_EXAMEN_EPM`.

4. Importa la colección de escenas: menú **Colección de escenas → Importar**, pulsa el botón **…** para buscar el archivo **`Escen_EXAMEN_EPM.json`** y acepta. Después, abre otra vez el menú **Colección de escenas** y haz clic en **Escen_EXAMEN_EPM** para activarla.

**Si el perfil sigue sin aparecer**, cópialo a mano en la carpeta de perfiles de OBS:

1. Cierra OBS.
2. Abre la carpeta de perfiles de OBS:
    - **macOS**: en Finder, menú **Ir → Ir a la carpeta…**, pega `~/Library/Application Support/obs-studio/basic/profiles/` y pulsa Intro.
    - **Windows**: pulsa **Windows + R**, escribe `%APPDATA%\obs-studio\basic\profiles` y pulsa **Aceptar**.
    - **Linux**: abre `~/.config/obs-studio/basic/profiles/` (si instalaste OBS con Flatpak: `~/.var/app/com.obsproject.Studio/config/obs-studio/basic/profiles/`).
3. Si ya hay una carpeta `Perf_EXAMEN_EPM` (o con el nombre de la carpeta del zip, como `EXAMEN_OBS`) que dejaron los intentos fallidos, bórrala.
4. Copia ahí la carpeta **`Perf_EXAMEN_EPM`** del zip.
5. Abre OBS y actívalo desde el menú **Perfil → Perf_EXAMEN_EPM**.

La plantilla trae una fuente llamada **"Pantalla"** preparada para Linux. Si usas **Windows o macOS** (o Linux sin Wayland), al activar la colección aparecerá un aviso de que falta esa fuente. Es normal: se soluciona así.

1. Cierra el aviso.
2. En el panel **Fuentes**, selecciona **"Pantalla"** y bórrala con el botón de la papelera.
3. Pulsa el botón **+** y elige la captura de pantalla completa de tu sistema:

![Añadir la captura de pantalla](assets/cap1.png)

- Windows → **Captura de pantalla**
- macOS → **Captura de pantalla de macOS**
- Linux con Wayland → **Captura de pantalla (PipeWire)** (ya viene en la plantilla; OBS te pedirá elegir qué pantalla compartir)
- Linux con X11 → **Captura de pantalla (XSHM)**

4. Llámala **"Pantalla"** y acepta.
5. Asegúrate de que queda **la última** de la lista de fuentes, debajo de "Nombre" y "Reloj". Si queda arriba, tapará el nombre y el reloj: arrástrala hacia abajo o usa la flecha ↓.

**La captura debe ocupar toda la grabación.** Uses el sistema que uses (también en Linux con Wayland, si te quedas con la fuente "Pantalla" que trae la plantilla), tu escritorio tiene que llenar **toda** la vista previa de OBS, sin bordes negros alrededor. Si se ve reducido dentro de un recuadro, haz clic derecho sobre la fuente **"Pantalla"** → **Transformar** → **Ajustar a la pantalla** (o selecciónala y pulsa **Ctrl+F**; en macOS, **Cmd+F**). Si tu pantalla no es panorámica (16:9), pueden quedar franjas finas a los lados o arriba y abajo: eso es normal.

**Solo en macOS:** al añadir la captura, el sistema te pedirá permiso de **grabación de pantalla** para OBS. Sin ese permiso la captura sale en negro, así que dáselo:

1. Abre **Ajustes del Sistema → Privacidad y seguridad → Grabación de pantalla y audio del sistema** (en versiones antiguas de macOS se llama solo **Grabación de pantalla**).
2. Activa el interruptor de **OBS**.
3. macOS te pedirá **salir y volver a abrir** OBS: acepta. Al volver a abrirlo, comprueba que la fuente "Pantalla" ya muestra tu escritorio; si sigue en negro, haz doble clic sobre ella y elige tu pantalla en **Pantalla**.

Si OBS te pide también permiso de micrófono, cámara o accesibilidad, no hace falta que lo des: para el examen solo se graba la pantalla.

💡 Haz esta configuración **antes del día del examen**, porque en macOS hay que reiniciar OBS después de dar el permiso.

---

## Paso 2 — Comprobar que el reloj aparece

La plantilla ya incluye una fuente de tipo **Navegador** llamada **"Reloj"**, con el reloj ya integrado (no necesitas ningún archivo aparte ni conexión a internet). No tienes que crearla ni tocarla, solo comprobar que aparece en la esquina de la pantalla en la vista previa:

![Fuente del reloj](assets/cap2.png)

Si no la ves, comprueba que el ojo junto a la fuente "Reloj" en el panel **Fuentes** está activado. Si aun así no aparece, avisa a tu profesor/a.

---

## Paso 3 — Escribir tu nombre

1. En el panel **Fuentes**, busca la fuente de texto llamada **"Nombre"**.
2. Haz doble clic sobre ella (o selecciónala y pulsa **Propiedades**).
3. Borra el texto de ejemplo **"NOMBRE APELLIDOS"**.
4. Escribe tu nombre y apellidos reales.
5. Cierra la ventana de propiedades.

![Editar el nombre](assets/cap3.png)

⚠️ Importante: la fuente debe ser de tipo **Texto (FreeType 2)**. Si por error creas una nueva y tu sistema te ofrece **Texto (GDI+)**, no la uses — esa variante solo existe en Windows y en Mac/Linux no aparecerá.

---

## Paso 4 — Elegir dónde se guarda el vídeo

La resolución, los FPS (1) y el formato de grabación (MP4) ya vienen preconfigurados en el perfil que has importado. No cambies nada en **Ajustes → Vídeo**.

![Ajustes de vídeo ya preconfigurados](assets/cap4.png)

Lo único que debes revisar es la carpeta donde se guardará la grabación:

1. Abre **Ajustes → Salida** y ve a la pestaña **Grabación**.
2. En **Ruta de grabación**, pulsa **Examinar** y elige tu carpeta **Vídeos** (o la que te indique tu profesor/a).
3. Pulsa **OK**. No toques ningún otro ajuste de esa pantalla.

![Elegir la ruta de grabación](assets/cap5.png)

### ¿Ya tenías el perfil de antes? Actualízalo

Si importaste el perfil antes del 26 de noviembre de 2026, tiene la configuración antigua: el vídeo ocupa más y a veces los archivos pasan de 50 MB y no caben en Aules. Cámbialo a mano en **Ajustes → Salida**, pestaña **Grabación**, y deja estos valores:

- **Control de la frecuencia**: `CRF`
- **CRF**: `23`
- **Opciones x264 (separadas por espacio)**: `vbv-maxrate=250 vbv-bufsize=250`
- **Intervalo de fotogramas clave (0=auto)**: `60`
- **Dividir archivo automáticamente**: activado, con **Dividir por tamaño**
- **Tamaño de división**: `45` MB

Pulsa **OK**. No cambies nada más.

También puedes borrar el perfil viejo (**Perfil → Eliminar**, después de activar otro) e importar el nuevo `EXAMEN_OBS.zip` como en el paso 1. En ese caso vuelve a elegir la carpeta de grabación (paso 4).

---

## Paso 5 — Grabar el examen

1. Comprueba en la vista previa de OBS que se ven **tu nombre** y **el reloj con los segundos** en la esquina de la pantalla, y que tu escritorio ocupa toda la vista previa, sin bordes negros alrededor.
2. Pulsa **Iniciar grabación**.
3. Realiza el examen con normalidad.
4. Al terminar, pulsa **Detener grabación**.
5. Sube el archivo de vídeo resultante (está en la carpeta que elegiste en el paso 4) junto con la solución del examen, tal como te indique tu profesor/a.

⚠️ OBS divide automáticamente la grabación en varios archivos de unos 45 MB, porque Aules no admite ficheros de más de 50 MB. Cuánto dura cada archivo depende de lo que se mueva tu pantalla: si cambia poco, un solo archivo dura varias horas, y con mucho movimiento (por ejemplo, un vídeo a pantalla completa) puede durar unos 20 minutos. Si te salen varios vídeos con la fecha y hora en el nombre, **súbelos todos**, no solo el último.

