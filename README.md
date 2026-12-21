# TEZCATL para Windows · Descargas

**TEZCATL** es una plataforma independiente de inteligencia cívica sobre México: reúne datos públicos y oficiales
(economía, presupuesto, leyes, elecciones, noticias y más) y dice de dónde sale cada cifra. No es un sitio del
gobierno.

Este repositorio **sólo contiene los instaladores y el paquete para memoria USB** de la app de Windows y sus notas de versión. El código fuente es
privado.

---

## Descargar

1. Entra a **[la última versión](../../releases/latest)**.
2. En «Assets», descarga **`TEZCATL-Instalador-X.Y.Z.exe`**.

Requisitos: Windows 10 u 11 de 64 bits, unos 500 MB libres e internet para descargar los datos públicos.

## Instalar

1. Abre el archivo descargado.
2. Si aparece **«Windows protegió su PC»**, elige **«Más información» → «Ejecutar de todas formas»**.
   Aparece porque el instalador todavía no tiene firma digital. Si quieres, antes compara su huella (ver abajo).
3. Elige **«Instalar para mí solamente»**: funciona igual y no pide permisos. «Para todos los usuarios» conviene cuando
   varias cuentas de Windows usan el equipo, y pide permiso de administrador.
4. Lee y acepta los términos y el aviso de privacidad.
5. Deja marcado **«Crear un acceso directo en el escritorio»** y pulsa **Instalar**. Al terminar, TEZCATL se abre solo.
6. Crea tu cuenta para entrar: vive sólo en tu equipo, no se envía a ningún servidor y no pide confirmar el correo. La
   primera que crees queda como **administradora**.

## Pasarlo a otra persona en una memoria USB

1. En «Assets», descarga **`TEZCATL-USB-X.Y.Z.zip`**.
2. Clic derecho → **«Extraer todo»**, y copia la carpeta **TEZCATL** completa a la memoria.
3. En la otra computadora: abrir esa carpeta y doble clic en **INSTALAR_TEZCATL**. Comprueba el instalador antes de
   abrirlo y no necesita internet.

La carpeta trae una guía con imágenes de cada ventana (también en PDF para imprimir) y, para quien usa Claude, un ayudante
que acompaña paso a paso por chat. Tu cuenta y tus datos no viajan en la memoria.

## Usar

Doble clic en el ícono **TEZCATL** del escritorio. Se abre en su propia ventana; para cerrarla, cierra la ventana.
¿Primera vez? Pulsa el botón **?** de arriba: la guía explica cada sección en dos minutos. Hay una guía especial
para periodistas.

## Actualizar

TEZCATL avisa al abrir si hay una versión nueva. También puedes ir a **Ajustes → Aplicación** (o a Inicio →
TEZCATL → «Buscar actualizaciones») y pulsar **«Descargar e instalar»**. La app descarga el instalador de este
repositorio, comprueba su huella SHA-256 y sólo entonces lo abre. Tus datos se conservan.

## Desinstalar

Configuración de Windows → Aplicaciones → TEZCATL → Desinstalar. Al final te pregunta si también quieres borrar tus
datos; si respondes «No», se conservan para cuando vuelvas a instalar.

## Comprobar que el instalador es auténtico (opcional)

Cada versión trae un archivo `.sha256` con la huella del instalador. En PowerShell, dentro de la carpeta de
descargas:

```powershell
Get-FileHash .\TEZCATL-Instalador-X.Y.Z.exe -Algorithm SHA256
```

El resultado debe ser igual al texto del archivo `TEZCATL-Instalador-X.Y.Z.exe.sha256`. Si no coincide, no lo abras.

## Privacidad

- Todo se guarda en tu equipo, en `%LOCALAPPDATA%\TEZCATL`. No hay publicidad, no se venden datos y no se envían
  estadísticas de uso.
- La app se conecta a internet para descargar datos de fuentes públicas oficiales y para buscar actualizaciones en
  este repositorio.
- Términos completos: [TERMINOS_Y_PRIVACIDAD.txt](TERMINOS_Y_PRIVACIDAD.txt).
