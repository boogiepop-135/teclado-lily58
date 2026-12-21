# Firmware Lily58 con OLED y Ñ

## Archivos
- `build.yaml` - Configuración de compilación para OLED
- `config/west.yml` - Dependencias de ZMK
- `config/lily58.conf` - Configuración del teclado
- `config/boards/shields/lily58/lily58.keymap` - Layout con Ñ
- `.github/workflows/build.yml` - Compilación automática en GitHub

## Características
- ✅ OLED displays (pantallas brillantes)
- ✅ Ñ en la tecla del punto y coma
- ✅ Wireless Bluetooth
- ✅ RGB Underglow
- ✅ Encoders: control de volumen

## Instrucciones

### 1. Crear repo en GitHub
1. Ve a https://github.com/new
2. Nombre: `lily58-oled`
3. Público
4. NO marques "Add README"
5. Crear repositorio

### 2. Subir archivos
1. En GitHub, clic en "uploading an existing file"
2. Arrastra todos los archivos manteniendo las carpetas
3. Commit changes

### 3. Compilar
1. Ve a la pestaña **Actions**
2. GitHub compila automáticamente (5-10 min)
3. Cuando termine, clic en el build
4. Baja a **Artifacts** y descarga el `.zip`

### 4. Flashear
1. Descomprime el archivo
2. Busca:
   - `lily58_left-nice_nano_v2-zmk.uf2`
   - `lily58_right-nice_nano_v2-zmk.uf2`
3. Conecta mitad izquierda por USB-C
4. Presiona RESET dos veces rápido
5. Arrastra el archivo `left...uf2` a la unidad NRF52BOOT
6. Repite con la mitad derecha

### 5. Conectar Bluetooth
1. Enciende ambas mitades
2. Windows → Bluetooth → Agregar dispositivo
3. Busca "Lily58" y conéctalo

## Uso
- **Ñ**: Tecla donde estaba `;`
- **Ñ mayúscula**: Shift + esa tecla
- **Lower** (thumb izquierdo): Símbolos, números, F-keys
- **Raise** (thumb derecho): Flechas, navegación, multimedia
