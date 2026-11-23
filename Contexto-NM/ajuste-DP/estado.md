---
autor: Claude (sesiones del proyecto claude.ai)
creado: 2026-10-04
editores: []
estado: vigente
pendiente: ""
---

# NTVTM · Ajuste [DP] — estado y convenciones

## Entregas
- 2 de octubre de 2026 — **ATÁVICO** (31 de agosto, unidad posterior al cap. 48 *Rainbow Weeks*).
  - `NTVTM_ATAVICO_Version_I.pdf` (8 págs.) y `NTVTM_ATAVICO_Version_II.pdf` (7 págs.).
  - Texto limpio de ambas versiones en `atavico.md` (copiable al manuscrito).
- 3 de octubre de 2026 — **Cap. 49 «Club X9K»** (31 de agosto, tarde y noche; posterior a ATÁVICO). Skai lo programó para empezar a las 20:30 (GMT-5).
  - Base: el borrador de Skai, guardado en `borrador_49_club_x9k.md` (texto del PDF «Borrador», 3 págs.).
  - Contexto leído en el manuscrito: ATÁVICO tal como lo escribió Skai, caps. 47–48, HADO, Duelistas, Otrora y el cierre del cap. 44 («Catorce»).
  - `NTVTM_Club_X9K_Version_I.pdf` (10 págs.) y `NTVTM_Club_X9K_Version_II.pdf` (9 págs.).
  - Texto limpio en `club_x9k.md` (copiable al manuscrito); fuente con marcas en `club_x9k_fuente.txt`; ensamblador `build_49.py`.
- 6 de octubre de 2026 — **Cap. 50 «Metanoia»** (viernes 11 de septiembre de 2020, tarde y anochecer; posterior al cap. 49).
  - Base: el borrador de Skai, guardado en `borrador_50_metanoia.md`. La primera línea del PDF repite el encabezado del borrador del 49; el encargo aclara que es el cap. 50.
  - Se partió del cap. 49 tal como Skai lo escribió en el manuscrito (balacera con convoy, camioneta blindada, muertos en la calle, zumbido en el oído de Ismael, «Querías algo de acción…»), no de las versiones [DP] del 49.
  - Contexto leído: caps. 47–49, ATÁVICO y el marco «La última semana» (16 de septiembre); además, Duelistas, HADO, «Cuarto creciente», La Cromática y el cap. 31.
  - `NTVTM_Metanoia_Version_I.pdf` (5 págs., ~1 300 palabras) y `NTVTM_Metanoia_Version_II.pdf` (5 págs., ~1 040 palabras).
  - Texto limpio en `metanoia.md` (copiable al manuscrito; tachados con U+0336, iniciales de la II en negritas); fuente con marcas en `metanoia_fuente.txt`; ensamblador `build_50.py`.

## Qué hace cada versión
### ATÁVICO
- **Versión I — poética / profética.** Abre en la mirada de Alondra. Mitología del manuscrito sin subrayar:
  - la postura y los «cuarenta minutos» del sueño de principios de 2021;
  - las vueltas como manecilla (gato-reloj) en el registro;
  - el sol que se come «primero el rojo» y el amarillo que dura menos (letrero de Rainbow Weeks / semáforo de Sara);
  - la palma sobre la puerta de Alejandra; el mazapán que se deshace entre los dedos;
  - las cuatro medias lunas en el pañuelo de la rectora (*Cuarto creciente*); «Se sentaba ahí» y el espacio que sobra a los costados;
  - el gesto del meñique en el oído izquierdo y «Él también hacía eso»;
  - la camioneta oscura («Todas eran iguales»); el viento que entra al abrirse el portón.
- **Versión II — registro habitual; estructura basada en el título.**
  - Siete secciones cuyas iniciales forman A·T·Á·V·I·C·O (iniciales elevadas en oro en el PDF).
  - Calco invertido de los caps. 1–2: charco y «Carajo…», vigilante presente, «nombres, fechas, corazones», «Montelara» sin silbidos, la voz del «reporte», «Ocho pasos», «El portón, esta vez, no guardó silencio».
  - Frases heredadas de Marco: «Vamos… hay que moverse», «Como quieras», «Hoy la dejé faltar».
- **Comunes.** Rectora española con léxico peninsular ocasional (lleváis, vale, venga, majo / figúrate); «Ya nos habíamos cogido mucho… —suspiró— cariño», en minúscula para sostener las dos lecturas; ante el guardia, Ismael dice «Mi papá… falleció».

### Club X9K
- **Versión I — poética / profética** (~2 300 palabras, seis escenas).
  - La franja de sol que parte la sala (eco de *Cuarto creciente*); Alejandro en el sofá a oscuras.
  - La película de Westties es *Encuentros cercanos del tercer tipo*, sin nombrarla: la montaña de puré de papa y las cinco notas. Ismael pausa en la cuarta: «La quinta se quedó sin sonar». Alejandro: «—Ojalá a mí» (eco de «Solo soy un visitante»).
  - El cumpleaños se delata con «El viernes me dijiste que tenías catorce» (cap. 44).
  - La puerta: nudillos frotados contra la palma (cap. 47) y «…Pasa». Lámpara encendida sobre la urna, gorra roja de Ismael en la silla, rojo del índice corrido (cap. 48). Razones extrañas: los zapatos, los hoyos de las bolas, «no lo puedo dejar solo». Insulto: «pendeja».
  - La espera termina cuando las luminarias del sendero se encienden solas (simetría con el amanecer de ATÁVICO).
  - Boliche con luz negra y alfombra de estrellas: «En el cielo de Massaul no había estrellas. Ahí estaban todas».
    - El encargado reconoce a Alejandro («Ya no te van a quedar los del veintidós») y busca a alguien detrás de ellos.
    - En la pantalla: ISMA, WESTT, CUMPLEAÑERO. El asiento vacío se llena de chamarras.
    - Alondra brinca «con las dos manos en alto. Ninguna en la mejilla».
    - «No lo pienses demasiado» (frase de Marco, cap. 31). Las barreras que alguna vez subieron por Alejandro.
    - Mazapán con el encendedor como vela; Alejandro lo guarda entero.
  - Registro de Alondra: «siempre le queda uno», «el piso tiene estrellas».
  - Regreso y balacera:
    - «Esta ya es de nosotros… De Marco».
    - Una camioneta idéntica frena del otro lado del cruce; se ven reflejados en ella (Duelistas).
    - El semáforo cicla sin que nadie avance («Amarillo. Duró menos que nunca»). La mano de Alejandro va a la cintura y no encuentra nada.
    - El zumbido y el meñique en el oído izquierdo (gesto de Marco); el acúfeno no se va.
    - «—No es posible». Cierre: la ventanilla «se había estrellado» a la altura de la cara de Alondra (el cristal estrellado del sueño de 2021).
- **Versión II — registro habitual; estructura basada en el título** (~2 050 palabras).
  - Siete secciones con iniciales C·L·U·B·X·9·K, elevadas en ámbar: «Cada tanto…», «La camioneta…», «Un golpe…», «Bajó solo.», «X9K.», «9, marcó la pantalla.», «Kilómetro y medio».
  - CLUB ocurre en la casa (cuatro secciones) y X9K afuera (tres). En el letrero solo enciende «X9K»; «Club» sigue apagado.
  - El cumpleaños se delata con el mensaje de Lili («FELIZ CUMPLEEE!!! : D» / «¿Mi hermana sabe y nosotros no?»). Katerine: «¿Van a cenar aquí, joven?» / «Sí. Temprano.»
  - Razones extrañas: las uñas frescas, el peso de las bolas, «alguien se tiene que quedar». Insulto: «berrinchuda». «—¿Lo vas a dejar? / —Ya está grande. / —Desde hoy.»
  - En la pantalla, Alejandro se registra como MO. «¿Qué es una chuza?». Siempre deja un pino: nueve por cuadro, 90 exactos (ISMA 118, WESTT 64).
  - Regreso: el celular del Sapo se enciende, no contesta y baja el corrido (ambigüedad). «Ya estamos en lo de Marco… Que aquí no pasa nada». Cierra en «—No es posible», con la vista en el letrero de Arturo Mondragón.
- **Comunes.**
  - «Vaya cumpleaños». «Dice que no sabe»: Alejandro repite lo que Alejandra dijo.
  - Lectura de «darle algo nuevamente como su mano derecha»: «Le iba a probar/demostrar que podía volver a confiar en mí… su mano derecha» (enlaza con el disparo accidental de HADO).
  - La balacera de San Ordel (HADO) sirve de comparación. Nadie resulta herido; quién disparó queda abierto.

### Metanoia
- **Versión I — poética / profética** (tres escenas: sala, comedor, noche).
  - Abre en Alondra, boca abajo en el sofá. Registro con el último renglón tachado y todavía legible: «no se si decirle a Ismael que» (qué, no se sabe; el final puede o no completarlo). Es «el tercer renglón que tachaba» (el marco del 16 tiene «dos renglones tachados») y cierra la libreta sobre el pulgar (gesto del marco).
  - *Tercer tipo*, de Enjambre (del disco *Imperfecto extraño*, 2017), en repetición. Vuelve en la última línea, bajito, desde los audífonos que le cuelgan del cuello: «La misma canción».
  - Las voces «cambiaron de piso»; la de Ismael, «más alta de lo que su garganta acostumbraba» (su tono bajo, cap. 47). «—…no es huir, Ale».
  - Noticiero en fragmentos:
    - al cambiar de canal pasa la telenovela de la mujer de negro que golpea una puerta (cap. 48), y Ismael la salta más rápido;
    - el mapa con el rojo bajando del norte, «como la humedad cuando vuelve a reclamar un techo» (el girasol de Sara);
    - el panelista: «El giro»;
    - el alcalde arremangado, con el brazo en alto (La Cromática);
    - «bajo control», dicho a la sala vacía.
  - Comedor:
    - el cuadrado de luz en el piso (Duelistas); Alejandra se para dentro y después sale de él;
    - Ismael rodea la mesa rozando los respaldos y se sienta en la cabecera: «Desde ahí, cualquiera quedaba más lejos de lo necesario» (el escritorio de Marco en HADO);
    - Alejandra llega por el otro lado: entre los dos completan la vuelta;
    - «Por supuesto que no»: Alejandro busca la mirada de Ismael y no la encuentra (la sospecha sobre Leo, que Alejandra no conoce);
    - las palmas de Alejandra quedan empañadas en el barniz y se borran de las orillas hacia adentro;
    - al salir, Alejandra pasa junto a Westties sin mirarla.
  - Noche:
    - el cuadrado se alarga, trepa por la pared, se hace raya y desaparece;
    - «Esa noche, la luna no partió nada. Saldría tarde, de madrugada, mordida del otro lado» (menguante del 11/09/2020, ~35 %, sale hacia las 02:26; inversión de «Cuarto creciente»);
    - el zumbido: «Podía ser el refrigerador. Podía no serlo» (acúfeno de Marco / el refrigerador de Otrora); la mano va hacia la oreja y se detiene a medio camino;
    - «No supo cuánto llevaba ahí» (el sueño de 2021);
    - «Tuvo que levantar la barbilla para verla» (inversión del cap. 47);
    - «No dejaba que nadie se lo tocara. A ella la dejó» (el cabello, cap. 31);
    - las manos de Ismael se quedan en el aire.
- **Versión II — registro habitual; estructura basada en el título.**
  - Ocho movimientos con iniciales M·E·T·A·N·O·I·A, elevadas en azul tinta:
    - «Media hora…», «El control…», «Terminaron en el comedor.», «A Alejandro la mirada…», «No respondió de inmediato.», «Oscureció…», «Intentó enderezarse.», «Al llegar a su costado…».
    - Un solo «• • •» (el salto a la noche); los demás movimientos se separan con espacio.
    - La bisagra META | NOIA cae en «No respondió de inmediato», cuando Ismael rodea la mesa.
  - Subtexto de *metanoia* (cambio de mente, corrección, dar la vuelta):
    - «pensar» en cuatro sentidos: «lo pienses», «no pienso irme», «pensar en algo», «pensar en una vida simple»; además, «No tuvo que pensarlo» y el cierre «Por un rato, tampoco intentó pensar en algo»;
    - el panelista: «Esta gente no cambia. Nomás se cambia el nombre» (FEM → MEDA);
    - Alejandro pasa del encogimiento de hombros a «Esta vez, Alejandro sí levantó la vista»;
    - Alondra se corrige a media frase («—No. En pocas palabras…»): la figura retórica de la metanoia;
    - Ismael repite lo mismo de arriba, «solo que más despacio».
  - Otros detalles: «Todo el mundo lo sabe, Ismael» (Duelistas); «Ese inútil» (cap. 44); Katerine se asoma desde la cocina y se vuelve a meter; plato tapado y frío junto al codo; olor a cigarro desde el patio; «cuando me contaste primero a mí»; «Hace once días casi no regresamos».
- **Comunes.**
  - «hasta entonces» del borrador se lee como respuesta a «no podemos hacer mucho al respecto»: «No hasta que podamos» (I) / «No hasta que se pueda» (II).
  - «difteria» = «difiero»: «Ahí sí difiero, hermano».
  - La MEDA y la FEM solo se nombran en el noticiero; su relación con Marco se infiere. El alcalde mayor Saúl Villanes pidió al Ejército «a unos meses de iniciar su mandato».
  - «(Westties)» se leyó como sujeto de «nunca se adaptó»: «Yo nunca me acostumbré a esto. A vivir entre armas».
  - Ismael le contó el plan a Westties la noche anterior, antes que a Alejandra.

## Convenciones de diseño [DP]
- Página Letter; papel #FBFAF6; márgenes laterales de 37 mm.
- Texto: Source Serif 4 a 11 pt, interlineado 1,56, justificado; sangría de 1,55 em en párrafos y diálogos, sin espacio entre párrafos; primer párrafo de cada sección sin sangría.
- Fraunces para títulos e iniciales; Inter para cornisas; IBM Plex Mono para folio, etiquetas y texto de pantalla o letreros; emojis en spans con Noto Color Emoji.
- Cornisa: «NTVTM · [título]» y «Versión I / II». Pie: «Manuscrito de Skai» y folio.
- Registro de Alondra en cursiva violeta con filete lavanda; su ortografía se respeta. Los renglones tachados van con línea en azul tinta.
- Las emisiones de televisión van en cursiva con raya, como en el cap. 41; las acotaciones del narrador, en redonda.
- Paletas por capítulo:
  - ATÁVICO: violeta de la Parte 5 (#5D3185, #8A4FB5) + oro viejo (#9A7329; #73561B para texto) + alba (#B4533C, #EBDDB0) sobre noche (#1A1127). Separadores en oro viejo.
  - Club X9K: violeta de la Parte 5 + neón magenta (#A8327F, separadores de la Versión I) + ámbar de arbotante y marcador (#B0721A: iniciales de la Versión II, separadores de la II y filete del título) sobre noche (#140C1F); lavanda #CDB6E3 y crema #F1EAD8 en la portada I.
  - Metanoia: violeta de la Parte 5 + azul tinta (#2E4192: iniciales y separador de la II, letras de la portada II, tachados) + cobre del último sol (#B5653C: filete del título y separadores de la I; #E2A273 en la portada I) sobre noche azulada (#0B0E1D); lavanda #C6C3E6 y crema #EEE8D9 en la portada I.
- Portadas:
  - ATÁVICO I: cielo nocturno con esfera de 60 marcas (luminarias), manecilla en el minuto 40 y sol naciendo entre colinas.
  - ATÁVICO II: portón de siete barrotes rematados por las letras del título.
  - Club X9K I: noche sin estrellas; la pista de boliche como carretera hacia el horizonte (flechas y línea de falta); los diez pinos como constelación, con un solo pino encendido y «estrellado»; luna gibosa a la que le falta una orilla; la K del título más apagada.
  - Club X9K II: marcador de diez cuadros; C L U B X 9 K en ámbar en los siete primeros y tres cuadros sin jugar; flechas de pista en V.
  - Metanoia I: noche azulada; sobre la línea del zoclo, las fases del cuadrado de luz como un almanaque (cuadrado, rectángulo, raya, contorno vacío) y, al final, la luna menguante iluminada a la izquierda, asomando apenas sobre la línea.
  - Metanoia II: la mesa del comedor en planta con ocho sillas: M en una cabecera, E·T·A arriba, N en la otra cabecera (sombreada: ahí se sienta Ismael), O·I·A abajo; un trazo punteado en cobre va de M a N por encima de E·T·A; dos marcas tenues de manos en la esquina de N.
- Capitular de la Versión I: Club X9K y Metanoia la usan a dos líneas (3,42 em), para que no empuje la sangría del segundo párrafo.
- Técnica: el Chromium sin interfaz no parte palabras en español y los guiones blandos ensucian la capa de texto, así que no se usan. Las rayas se unen a su palabra con spans `white-space:nowrap`, sin caracteres invisibles, para que el texto se copie limpio.

## Reconstrucción
- Fuentes tipográficas, en la carpeta de trabajo: `npm install @fontsource-variable/fraunces @fontsource-variable/source-serif-4 @fontsource-variable/inter @fontsource/ibm-plex-mono`.
- ATÁVICO: `build_dp.py` lee `version_I.txt` y `version_II.txt` y genera los PDF con Playwright/Chromium.
  - Marcas: `@@BREAK` (cambio de escena), `@@REG` … `@@ENDREG` (registro), cursivas con `*…*`.
  - Se obtienen de `atavico.md` quitando los dos espacios finales de cada línea, cambiando «•  •  •» por `@@BREAK` y el registro por su bloque.
- Club X9K: copiar `build_49.py` y `club_x9k_fuente.txt` a la misma carpeta y ejecutar `python3 build_49.py`.
  - Si faltan `version_I.txt` y `version_II.txt`, el script los parte desde `club_x9k_fuente.txt` (separador `@@@VERSION II`).
  - Marcas: las de ATÁVICO más `^^…^^` para texto de pantalla o letreros.
- Metanoia: copiar `build_50.py` y `metanoia_fuente.txt` a la misma carpeta y ejecutar `python3 build_50.py`.
  - Si faltan `version_I.txt` y `version_II.txt`, el script los parte desde `metanoia_fuente.txt` (separador `@@@VERSION II`).
  - Marcas: las del Club X9K más `@@GAP` (movimiento nuevo sin ornamento, con espacio), `~~…~~` (tachado) y `@@KEEP` … `@@ENDKEEP` (párrafos que no deben quedar en páginas distintas).
- Las portadas son propias de cada capítulo; para otro se rediseñan desde su paleta y sus motivos.
