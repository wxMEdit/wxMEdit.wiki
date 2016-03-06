<!-- vim: set ambw=single: -->
<!-- order by Language Name in English -->
**[简体中文](Home_zh_CN) [正體中文](Home_zh_TW) [English](/hltj/wxMEdit/wiki) [Deutsch](Home_de_DE) [日本語](Home_ja_JP) [Polski](Home_pl_PL) [Русский](Home_ru_RU) Español**
## wxMEdit
  * wxMEdit es un Editor Texto/Hexadecimal multiplataforma escrito en C++ & wxWidgets.
  * wxMEdit es una versión mejorada de [MadEdit](http://sourceforge.net/projects/madedit/) que ha sido descontinuado.
  * wxMEdit puede editar archivos en modos de Texto/Columna/Hexadecimal, y soporta muchas funciones útiles, por ejemplo, marcador, resaltado de sintaxis, codificaciones, ajuste de línea, contar palabras y comprobación de actualizaciones. 
  * wxMEdit soporta codificaciones comunes (UTF8/16/32, ISO-8859-x, CP125x, KOI8, GB18030, Big5, ...) no sólo en los modos Texto/Columna sino también en el modo Hexadecimal.
  * El propósito de este proyecto es proporcionar un editor de Texto/Hexadecimal continuamente mantenido con correcciones de errores, mejoras y refactorizar.

## Cambios principales desde MadEdit 0.2.9
  * Añadida nuevas **características matadoras**:
     * Soporte de BOM para GB18030.
     * Insertar secuencia ordenada.
     * Límite de palabra con caracteres Chino/Japonés/Tailandés/Lao/Khmer y Birmano etc.
     * Ajuste de línea cumple con el estándar Unicode® Anexo `#14`: Algoritmo de fin de línea Unicode.
  * Añadido comprobar automáticamente si hay actualizaciones.
  * Añdido soporte de marcador.
  * Añadido menú contextual del botón derecho para cada pestaña.
  * Añadido soporte para purgar historiales.
  * Añadido seleccionar una línea con triple clic.
  * Añadido archivo de sintaxis FreeBASIC.
  * Añadida una opción para colocar los archivos de configuración en el directorio %APPDATA% bajo Windows.
  * Mejorado el soporte para "Buscar / Reemplazar".
  * Mejorado el soporte para Mac OS X.
  * Mejorada la integración del sistema en Windows.
  * Mejorado el resultado de la detección de codificación.
  * Mejorado el soporte de edición Hexadecimal.
    * Añadidas más opciones para copiar/pegar el formato de datos en Area Hexadecimal.
    * Nueva característica añadida: Pegar con Sobreescritura en Area Hexadecimal.
  * Mejorado el soporte de codificación.
    * Añadido agrupación de codificaciones.
    * Añadidas nuevas codificaciones: ISO-8859-16, Windows-1258, KOI8-R, KOI8-U, GB18030, CP850, CP852, CP855, CP866, CP437 Variante para ASCII-Art.
  * Diálogos rediseñados con Code::Blocks wxSmith.
  * Traducciones actualizadas.
    * Añadida traducción al Español.
    * Añadida traducción al Ruso.
    * Añadida traducción al Alemán.
    * Añadida traducción al Polaco.
    * Actualizado Chino Simplificado, Chino Tradicional y traducciones Japonesas.
  * Solucionados muchos problemas y otros errores.
  * Mejora de contrucción y configuraciones de enpaquetado.

Ver [ChangeLog](/hltj/wxMEdit/blob/master/ChangeLog) para más cambios.

## Características
  * wxMEdit puede ejecutarse bajo las plataformas MS-Windows, Linux, FreeBSD y Mac OS X.
  * Comprueba si hay actualizaciones automáticamente.
  * Soporta marcador.
  * Edita archivos en los modos de Texto, Columnas y Hexadecimal.
  * En Modo  Hexadecimal, wxMEdit puede abrir archivos de gran tamaño de hasta 32 GB (INT_MAX*16).
  * Los usuarios pueden cambiar la codificación de archivos en tiempo de ejecución como los Navegadores Web.
  * Soporta muchos sistemas de codificación, por ejemplo:
    * Unicode (UTF-8, UTF-16/32 con Little o Big Endian);
    * ISO-8859-1~16, Windows-1250~1258;
    * KOI8-R/U;
    * MS936(GBK\*), GB18030, MS950(Big5\*), Windows-31J(Shift-JIS\*);
    * etc.
  * Soporta caracteres Unicode no-BMP Tales como CJK Ext-B/C/D/E, Letras Miao, Símbolos Matemáticos Alfanuméricos, Símbolos Musicales, Emoji, etc.
  * Si los usuarios introducen un carácter que no es compatible con la codificación actual, este carácter se convertirá a formato de escape Unicode (único formato de punto de código compatible actualmente).
  * Búsqueda & Reemplazo de expresiones regulares.
  * Abre varios archivos en una sola instancia.
  * Soporta resaltado de sintaxis de muchos lenguajes de programación:
    * awk, C/C++, CSS, diff/patch, D, DOS Batch Script, Flash ActionScript, HTML, Java, JavaScript, JSP, Lua, Pascal, PHP, Perl, Python, Ruby, UNIX Shell Script, x86 Assembly, XML, Fortran, TeX/LaTeX, Squirrel, C#, Visual Basic, ASP(VBScript), SQL, Verilog, VHDL, FreeBASIC.
  * wxMEdit puede ver los archivos ASCII-Art con fuente de espacio sencillo, por ejemplo:
    * Courier New bajo Windows/Mac OS X;
    * Andale Mono, Courier, Menlo, Monaco bajo Mac OS X;
    * Consola y Fijo bajo Sistemas Operativos como Unix; 
    * DejaVu Sans Mono, Free Mono, Liberation Mono, etc.
