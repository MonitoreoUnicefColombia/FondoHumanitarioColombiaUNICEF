PORTAL DE SOCIOS - FHC - Fondo Humanitario Colombiano

index.html reconoce las contraseñas de acceso general, socios, supervisores por clúster y equipos
PEAS y AAP. Abre automáticamente la vista del acceso, sin elegir un perfil.
En los accesos General, de supervisión por área y de los equipos PEAS y AAP,
el menú incluye «Abrir Power BI». El informe se abre en otra pestaña con los
permisos de la cuenta en Power BI. El acceso de socio no incluye ese enlace.
peas.html y aap.html conservan los enlaces existentes de los equipos; sus claves
funcionan también en index.html. No necesitan servidor Python, npm ni una API.
El acceso se abre con la contraseña del socio; los datos están cifrados dentro
del HTML y la contraseña se utiliza solo en el navegador. No se envía a GitHub.

PUBLICAR ESTE REPOSITORIO EN GITHUB PAGES
1. Subir los archivos de ESTA carpeta al repositorio en la rama main.
2. En GitHub: Settings > Pages > Build and deployment > Source: GitHub Actions.
3. Ejecutar el workflow o hacer push a main. El workflow publica exclusivamente
   index.html, peas.html, aap.html y .nojekyll. El enlace queda disponible en Pages y en Actions.

ACTUALIZAR DATOS
Los dos scripts de conexión actualizan los tres HTML después de exportar sus CSV.
Para actualizar ambas fuentes y generar el sitio solo una vez, ejecutar en la
raíz del proyecto FHC:
conda run -n DesarrolloVisu python 2_Scripts/conexion_kobo.py --sin-actualizar-portal
conda run -n DesarrolloVisu python 2_Scripts/conexion_kobo_peas_aap.py --sin-actualizar-portal
conda run -n DesarrolloVisu python 2_Scripts/generar_portal_socios_ocha2.py
Si ya existen los CSV, basta el tercer comando: no consulta la API de Kobo.
Actividades se lee solo del CSV consolidado, que incluye Salud y OHCHR si se
recibieron Excel; no se suman las copias auxiliares. Si falta PEAS/AAP, el
portal indica que todavía no se exportó esa fuente.
Después hay que subir los tres HTML actualizados (commit y push) para que GitHub
Pages muestre la nueva exportación. La actualización local no hace push.
Si Windows impide reemplazar los HTML sincronizados, el script avisa y genera
una carpeta hermana FondoHumanitarioColombiaUNICEF_actualizado. Usar la ruta
impresa o el ZIP correspondiente y copiar los tres HTML juntos al repositorio.
`--salida-sitio` permite elegir explícitamente otra carpeta de salida.

Las contraseñas están en contrasenas_socios_ocha2.csv, en la raíz del proyecto,
FUERA de esta carpeta publicable. Conservarlas y compartir cada una únicamente
con su socio. No subir el archivo de contraseñas, el .env ni las exportaciones
de Kobo al repositorio del sitio.
Las claves equipo_peas y equipo_aap están en contrasenas_equipos_ocha2.csv,
también en la raíz del proyecto y fuera del sitio publicable. Cada vista de
equipo contiene solo su componente y permite filtrar todos los socios. Las
respuestas individuales de encuestas se mantienen fuera de estos HTML.
Las nuevas claves de supervisión están en contrasenas_supervisores_clusters_ocha2.csv,
en la raíz del proyecto. Los cuatro alcances siguen los sectores operativos del
formulario: Protección de la niñez y acción contra minas, WASH, Salud y nutrición,
y Derechos Humanos. Cada clave solo abre su sector y sus socios. La vista muestra
el consolidado y permite seleccionar un socio, departamento o municipio.
Las claves de socios y equipos existentes se conservan al actualizar.

ACCESO GENERAL
La clave acceso_general se conserva en contrasenas_acceso_general_ocha2.csv,
en la raíz del proyecto, junto a las otras claves y fuera del sitio publicable.
Permite consultar todos los socios, sectores, metas, registros, atenciones
posteriores, suministros y resultados agregados PEAS/AAP. Los filtros permiten
seleccionar un socio, territorio y período. No contiene respuestas individuales,
nombres del personal ni tokens. Las personas únicas se recalculan con las celdas
municipales originales y la excepción Buenos Aires; no se suman totales de socios.
La misma clave se conserva al regenerar; --rotar-clave acceso_general la cambia.

FECHAS IMPORTANTES
El botón de calendario de la portada permite consultarlo sin contraseña.
Después de ingresar está disponible en Fechas importantes y en el resumen
de próximas fechas de Panorama, para todos los tipos de acceso.
Las ocho ventanas de cargue, cierres y entregas se leen automáticamente de
0_Planeación/0_fechas_claves/Fechas_informes_OneGMS.xlsx al regenerar.
Los textos cualitativos usan la fecha del cierre de datos, según el acuerdo del
taller, y se resaltan en verde azulado. Una fecha pasada no indica si se entregó
o no el reporte. El informe de cierre queda pendiente hasta definir su fecha.

Las contraseñas permanecen al regenerar. Para cambiar una:
conda run -n DesarrolloVisu python 2_Scripts/generar_portal_socios_ocha2.py --rotar-clave CODIGO
Publicar después los tres HTML. Las copias anteriores de un sitio estático
no pueden revocarse remotamente; una contraseña antigua puede abrir una copia
antigua. El portal no sustituye un sistema de usuarios con control en servidor.

Al generar desde otro equipo, sincronizar los cuatro CSV originales de claves
en la raíz del proyecto. El script se detiene si falta algún archivo o perfil.
Para dar de alta un perfil nuevo de forma intencional, usar
--crear-claves-faltantes y conservar el archivo actualizado en la raíz privada.

METAS Y ALCANCE
Las metas asignadas se leen de Metas por indicador.xlsx, por socio e indicador
y municipio. No se distribuyen por mes. Personas únicas usa las filas R=Sí de
planeación: suma municipal por clúster y máximo independiente de las ocho celdas
IDP/Host y sexo/grupo; Buenos Aires suma clústeres por excepción autorizada.
La cifra de cada socio se recalcula dentro de su alcance; no sumar esas cifras
para obtener el total del proyecto. El acumulado se recalcula hasta el corte.
Es una estimación agregada. Las edades siguen los rangos disponibles del Kobo
(15-18 y desde 19); no se reasignan personas de 18 años sin información individual.
Las variantes de indicadores se agrupan con las equivalencias del proyecto FHC.
PERSONAS NO NUEVAS tiene una sección propia en el portal y en Power BI.
El No del formulario core solicita solo personas_no_nuevas_atendidas, sin
desagregaciones. conexion_kobo.py conserva el registro en la base general y
exporta además la hoja Atenciones_no_nuevas y atenciones_no_nuevas_ocha2.csv.
Estas cantidades son atenciones por visita: no se suman a personas nuevas ni
al alcance único. La pestaña respeta filtros, alertas y el escenario elegido.
PEAS/AAP separa los resultados históricos del instrumento por edades. Para
6–17 y 18+ muestra encuestas, aciertos e ítems evaluables; no traslada los
umbrales anteriores al instrumento nuevo. No hay división entrada/salida,
metas de muestra, respuestas individuales, nombres del personal ni tokens.
La cobertura de mensajes PEAS de WASH es un seguimiento operativo: cociente de
personas alcanzadas y población objetivo reportada; no es alcance único.
El acceso a canales PEAS de Paz y Democracia quedó fuera de Actividades para
cálculo posterior; eventuales registros históricos no acumulan en el portal.
Los registros sospechosos se resaltan: una coincidencia no confirma duplicidad.
El escenario que cuenta una vez es preliminar; conserva visibles los registros.

Fuentes técnicas:
https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/deriveKey
https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
