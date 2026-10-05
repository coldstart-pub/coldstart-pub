---
layout: post
title: "Los errores que se volvieron IOC"
subtitle: "Lo que queda cuando ya no estás: rastro y consecuencia"
date: 2026-10-05
description: "Post-mortem de errores operativos recurrentes: los que dejan rastro técnico y los que dejan consecuencia irreversible."
---

Durante la evaluación de decenas de engagements autorizados (o tal vez no),
un patrón se repite con una consistencia incómoda: los incidentes no se
detectan por la intrusión. Se detectan por lo que quedó después. El movimiento
inicial casi nunca es el problema. El problema es lo que sobrevive al proceso
que lo creó, y que no necesita que nadie recuerde borrarlo para delatarnos.

Eso que sobrevive viene en dos formas. Una deja **rastro**: el artefacto
técnico, el archivo, el nombre, el log. La otra deja **consecuencia**: la
decisión que no se deshace, aunque no haya quedado nada en disco. La primera se
busca con un `grep`. La segunda se responde con un abogado. Las dos nacen del
mismo sitio, que es una decisión cómoda tomada una sola vez y que nadie revisó.

Este texto documenta las dos, porque casi nadie escribe las segundas: no hay
IOC que enseñar, y por eso se repiten más.

---

# Parte I — Lo que deja rastro

## 1. Scripts que se quedan en disco

El error más frecuente y el más silencioso. Se sube un script de enumeración a
`/tmp`, se ejecuta, se obtiene el resultado, y el script se queda ahí. A veces
en `/tmp`, a veces en `/dev/shm`, a veces junto al webshell, a veces en el home
del usuario comprometido. El operador ya pasó a la siguiente fase y no vuelve a
mirar.

Lo que queda es un artefacto autocontenido que explica toda la metodología:
nombres de targets, endpoints, payloads, a veces el comentario de cabecera con
la fecha. No hace falta reconstruir la cadena de ataque: está escrita en un
archivo de texto en la máquina.

```
$ ls -la /tmp/
-rw-r--r-- 1 www-data www-data  1423 Oct  3 14:22 enum_v2.sh
-rw-r--r-- 1 www-data www-data  8821 Oct  3 14:25 sqlmap_out.log
-rw-r--r-- 1 root     root        4096 Oct  3 14:31 .hidden_stage
```

> **IOC resultante:** archivos ejecutables o de texto en directorios temporales,
> creados por el usuario del servicio web, con nombres de script y logs de
> herramienta. La correlación con la operación es trivial porque el archivo
> nombra al target.

## 2. Identificadores con codename operativo

Este lo cometemos todos, y es el que más duele porque es premeditado, no
accidental. Al crear una cuenta de prueba, una ruta, una tarea programada o un
servicio, el nombre sale con el sello del equipo: el codename del proyecto,
la palabra `pentest`, `test`, `redteam`, `pwn`, `exploit`. Es cómodo para el
operador —reconoce lo suyo— y es el indicador más directo que existe.

El problema no es solo que se lea. Es que **viaja**.
- Va al log de creación de usuario del dominio o del host.
- Va al `command line` registrado por el EDR.
- Va a la entrada de persistencia (nombre de la tarea, del servicio).
- Va al reporte de un tercero y, desde ahí, a Google.

Un nombre como `svc_<codename>` en un servidor es una confesión firmada.

```
# lo que se hace por comodidad
useradd <codename> -M -s /usr/sbin/nologin
schtasks /create /tn "pentest_persist" ...

# lo que sobrevive en los logs
Oct  3 14:40:11 srv useradd[29841]: new user: name=<codename>, UID=1003, ...
```

> **IOC resultante:** cualquier identificador externo que contenga la marca del
> operador o del tipo de trabajo. Es un indicador de búsqueda directa: un
> `grep -ri "<codename>\|pentest"` sobre config, tasks y logs lo encuentra.

La regla real: **el identificador se alinea al engagement, no al equipo**. Un
usuario de prueba debe parecer un usuario del entorno del cliente, no del
nuestro. Y jamás debe contener terminología de seguridad.

## 3. Ruido: peticiones sin freno

El agente no siente riesgo. Un humano afloja al quinto intento fallido porque
nota la temperatura. Un agente reintenta hasta agotar la lista, porque el
miedo no está en su código. El resultado es un volumen de peticiones que no
imita a ningún usuario: cientos o miles por minuto desde una sola IP, con
intervalos regulares.

El vector de detección no es el payload. Es la **tasa**. Cualquier WAF o
sistema de rate-limiting dispara sobre el patrón, y una vez disparado, todo lo
demás que hiciste en esa sesión queda bajo escrutinio.

```
# firma en el access log: 3000 peticiones en 60s desde una IP
203.0.113.7 - - [03/Oct/2026:14:52:01] "GET /api/v1/user/1 HTTP/1.1" 404
203.0.113.7 - - [03/Oct/2026:14:52:01] "GET /api/v1/user/2 HTTP/1.1" 404
203.0.113.7 - - [03/Oct/2026:14:52:01] "GET /api/v1/user/3 HTTP/1.1" 404
... (3000 líneas con delta de 20ms)
```

> **IOC resultante:** clustering temporal de peticiones desde una única
> fuente, con delta inter-request constante. Es la firma de automatización más
> fácil de detectar y la que más engagements quema.

La fricción hay que codificarla: rate limit por sesión, backoff exponencial,
jitter en los intervalos, y un tope duro de reintentos. El miedo de un humano
se traduce en `sleep` y en un contador.

## 4. Logs que el script deja sin querer

Un script descuidado se delata más por su salida que por su entrada. Guardar
el stdout a un archivo en el objetivo, imprimir cada respuesta completa,
escribir un log de depuración con la URL y el payload —todo eso son
artefactos que quedan y que documentan la intención.

El caso clásico: el script de enumeración deja `output.txt` con la lista de
usuarios y endpoints encontrados. No solo es un IOC: es el mapa del
reconocimiento, listo para el analista.

```python
# lo que se hace por comodidad al depurar
with open("/tmp/sqlmap_out.log", "w") as f:
    f.write(f"[+] probing {url} with payload {payload}\n")  # <- delata todo
```

> **IOC resultante:** archivos de salida (`.log`, `.txt`, `.out`, `.json`) en
> el objetivo que contienen payloads, URLs, respuestas o listas de hallazgos.
> El contenido del archivo es el hallazgo.

El script debe devolver por el canal que controlas —stdout capturado en tu
lado, o el C2— y no persistir nada en el objetivo. Si por necesidad escribe,
que escriba en memoria o en un lugar efímero, y que limpie en su propio exit.

---

# Parte II — Lo que deja consecuencia

Estos no dejan artefacto. No quedan en un archivo, no aparecen en un log, no
se encuentran con un `grep`. Por eso casi nadie los documenta: no hay IOC que
enseñar. Pero son los que de verdad cierran un engagement mal, porque la
consecuencia no se deshace.

Comparten una raíz: tratar lo irreversible como si fuera reversible. Todo lo
que se hace operando se puede deshacer —un shell se cierra, una cuenta se
borra, un escaneo se repite— excepto cuatro cosas.

## 5. Cuando limpiar es dañar

La OPSEC dice que hay que no dejar rastro. La OPSEC mal entendida lleva a
borrar todo lo que se tocó. Y ahí choca con algo que casi nunca se dice: la
limpieza excesiva también es un daño.

Borrar el `auth.log` de un servidor "para no dejar huella" borra también el
registro que el cliente necesitaba para su propia auditoría o su cumplimiento.
Modificar un registro en producción "para restaurarlo" puede romper una
integridad que alguien dependía de que existiera. Ejecutar el payload de
limpieza sobre un archivo que no era nuestro.

La regla que ordena esto: **el objetivo no es borrar lo que hiciste, es no
tener que borrarlo**. La acción limpia se diseña antes, para no dejar nada que
limpiar. Lo que ya quedó y no se puede revertir, se documenta y se reporta, no
se borra a ciegas.

> **Criterio:** antes de "limpiar" algo, la pregunta no es "¿cómo lo borro?" sino
> "¿el cliente necesitaba esto?". Si la respuesta es sí, la limpieza correcta
> es cero. Se reporta, no se toca.

## 6. La cadena de custodia del loot

Extraer credenciales, tokens, datos, y no registrar de dónde salió cada cosa.
Después, cuando aparece una credencial en un hallazgo, no hay forma de saber de
qué host vino, cuándo se capturó, ni con qué se usó. Y sin ese registro no se
puede demostrar que no se usó fuera de scope. La custodia no es burocracia de
auditoría: es la prueba de que se operó bien.

Cada pieza de loot debería llevar, en el momento en que se obtiene:

- Origen: host, usuario, método de obtención.
- Timestamp: cuándo se capturó.
- Alcance de uso: dónde se probó y dónde **no**. El "no" es tan importante como
  el "sí".
- Estado final: revocada, rotada, o entregada al cliente.

Sin esto, un hallazgo bueno se vuelve un problema de confianza después. "¿Por
qué tienes estas credenciales en tu equipo?" no debe tener que responderse de
memoria.

> **Criterio:** el loot no es botín, es evidencia. Se trata con el mismo rigor
> con el que se trata la prueba de un análisis forense, porque es exactamente eso.

## 7. El scope no es burocracia

El error humano que no es del agente sino de quien autoriza, heredado a quien
opera: tocar X+1 porque "el resto del engagement lo justifica". El scope dice
un dominio y el impulso dice probar el vecino. El scope dice una IP y la
comodidad dice barrer el rango /24 completo "por curiosidad".

El problema no es solo legal. Un dominio vecino puede ser de un tercero
alojado en el mismo proveedor, de otro cliente, o de un servicio compartido.
Tocar fuera de scope no es un desvío de estilo: es operar contra un sistema
para el que no hay autorización, y termina en una disputa legal, no en un
reporte.

- El scope se lee **antes** de cada paso, no una vez al principio.
- El dominio es del cliente o es un tercero. Confirmarlo no es paranoia, es
  parte del vector —y a veces es el hallazgo (subdomain takeover, hosting
  compartido).
- Lo que no está escrito como autorizado, no está autorizado. La inferencia no
  es autorización.

> **Criterio:** el scope no te frena, te delimita. Un engagement bien scopeado
> no es más pequeño, es más preciso — y el hallazgo dentro de scope es
> defendible, el de fuera no importa cuán bueno sea.

## 8. La prisa en las dos direcciones

La prisa rompe el juicio en dos direcciones opuestas, y las dos cuestan.

Hacia adelante: correr más de lo que el vector pide. Reintentar sin freno,
mandar el payload destructivo tres veces, tocar un sistema productivo sin
ventana. El agente no siente el riesgo del quinto intento; hay que ponerle el
freno en código, porque no lo va a sentir solo.

Hacia atrás: abandonar el vector real porque el primer intento falló. El
parámetro que no respondió con un payload pero sí con su codificación. El WAF
que bloqueó un intento y no estaba en el siguiente. Marcar "no vulnerable"
cuando la verdad es "no terminé de probar". Perder el hallazgo por impaciencia,
no por no verlo.

Las dos son la misma falta de paciencia. Una corre demasiado; la otra se rinde
demasiado pronto. El punto medio no es lentitud: es no confundir velocidad con
progreso.

- Un vector bloqueado no es un vector inexistente. Se anota, no se descarta.
- El quinto intento no es gratis. Tope, backoff, y una ventana que se respeta.
- "No lo encontré todavía" es una respuesta válida. "No existe" casi nunca lo
  es sin evidencia.

> **Criterio:** un hallazgo abandonado en el primer fallo es una conclusión
> falsa disfrazada de conclusión. La prisa no encuentra más: encuentra menos y
> lo reporta mal.

---

# Parte III — Contrarrestar en vez de recordar

Ninguno de los errores anteriores —ni los de rastro ni los de consecuencia— se
evita "teniendo cuidado". Se evitan con política: valores por defecto que se
niegan a producir el identificador sucio, tracking de todo lo que se depositó
en el objetivo, una lista de quema que se ejecuta antes de cerrar, y un scope
que se relee antes de cada paso. La memoria del operador no es un control de
seguridad.

El modelo es de tres capas: **prevenir** el identificador malo, **registrar**
lo que se desplegó, y **quemar** lo que quede.

### Prevención: neutralización de identificadores

Antes de que un identificador salga hacia el objetivo, pasa por una función
que lo valida contra una lista de marcadores prohibidos y lo neutraliza si
falla. En lugar de bloquear al operador con un error, genera un token neutro
con prefijo alineable al entorno y un sufijo aleatorio:

```python
FORBIDDEN_EXTERNAL_MARKERS = (
    "<codename>", "pentest", "hacker", "hacking", "pwn", "owned", "exploit",
)
_MARKER_RE = re.compile(
    r"(?i)(?:" + "|".join(re.escape(i) for i in FORBIDDEN_EXTERNAL_MARKERS) + r")"
)

def neutral_username(prefix="qa"):
    # 'qa' alineable al entorno; el resto es entropía
    return neutral_token(prefix, 8)

def validate_external_identifier(value):
    match = _MARKER_RE.search(str(value or ""))
    if match:
        return False, f"external identifier contains forbidden marker: {match.group(0).lower()}"
    return True, ""
```

El detalle fino: la validación es **contextual**. No bloquea cualquier comando
que mencione seguridad —eso rompería rutas internas legítimas—, sino
específicamente los comandos que crean cuentas (`useradd`, `adduser`,
`New-LocalUser`, `net user /add`). Ahí es donde el identificador se vuelve
permanente y visible:

```python
_ACCOUNT_CREATORS = {"useradd", "adduser", "new-localuser"}

def validate_external_command(command):
    parts = shlex.split(command)
    executable = Path(parts[0].lower()).name
    if executable in _ACCOUNT_CREATORS and len(parts) > 1:
        valid, reason = validate_external_identifier(parts[-1])
        if not valid:
            return False, reason
    return True, ""
```

Y para el texto que sale hacia afuera —evidencia, reportes, chats— una capa de
redacción: `safe_export_text()` pasa todo por el redactor de secretos antes de
que salga del entorno controlado.

### Registro: el registry de outputs

El error de fondo es que el operador no sabe qué dejó. La solución no es que
recuerde: es que todo lo que se crea quede inscrito en un registro desde el
momento en que se crea. Un `outputs_registry.json` por engagement, donde cada
artefacto se anota con su ruta, categoría, módulo y timestamp:

```python
def register_output(path, *, category, module="", description=""):
    entry = {
        "path": str(artifact),
        "relative_path": rel,
        "category": category,          # shell, loot, scan, exfil...
        "module": module,
        "description": description,
        "exists": artifact.exists(),
        "size_bytes": ...,
        "created_at": _now_iso(),
    }
    entries.append(entry)
    _atomic_write(reg_path, entries)
```

Con eso, la pregunta "¿qué dejé desplegado?" tiene respuesta en cualquier
momento, sin depender de la memoria entre sesiones. El registro **es** la
lista de quema —y también la cadena de custodia de lo que se extrajo.

### Quema: el checklist de cierre

Antes de cerrar el engagement, una lista fija que se recorre sin excepción.
No es una guía: es un gate. Si algo no está marcado, el engagement no cierra.
Y el gate respeta la Parte II: sólo se quema lo que era nuestro, nunca lo que
el cliente necesitaba.

```
[ ] Remover todos los shells/beacons desplegados en hosts comprometidos
[ ] Borrar cuentas creadas / restaurar contraseñas modificadas  (solo las nuestras)
[ ] Revertir cambios de configuración, sin tocar logs de auditoría del cliente
[ ] Borrar bash_history / auth.log SOLO de nuestras sesiones, no del servicio
[ ] Revocar API keys o tokens capturados durante la prueba
[ ] Borrar archivos de screenshots/loot del workspace (o archivar cifrado)
[ ] Rotar IPs del teamserver / destruir instancias redirector
[ ] Invalidar certificados autofirmados usados
[ ] Confirmar que no queda persistencia (tasks, crontabs, startup items)
[ ] Archivar findings.db y audit logs antes del cleanup
```

### Exposición del operador

Un caso aparte que también se contrarresta: la evidencia no debe contener
datos que identifiquen al operador. IPs públicas, hostnames personales,
user-agents del equipo. Una pasada sobre los hallazgos extrae las IPs públicas
(ignorando RFC1918) y avisa antes de que salgan en un reporte:

```python
_PUBLIC_IP_RE = re.compile(
    r'\b(?!10\.|172\.(?:1[6-9]|2\d|3[01])\.|192\.168\.|127\.)'
    r'(?:\d{1,3}\.){3}\d{1,3}\b'
)
# -> "OPSEC ALERT: N public IPs leaked in findings evidence"
```

### El contexto que lo hace posible

![Modelo de OPSEC del artefacto]({{ '/assets/img/opsec-artefacto.svg' | relative_url }})

---

# Cierre

Ninguno de estos errores requiere desconocimiento técnico para cometerse.
Requieren, cada uno, una decisión cómoda tomada una sola vez. Los de rastro se
componen; los de consecuencia no se deshacen. Y ninguno —ni unos ni otros— se
resuelve con disciplina del operador: se resuelven con política. Defaults que
rechazan el identificador sucio, un registro que sabe qué se desplegó y de
dónde salió cada cosa, una lista de quema que se ejecuta como gate, y un scope
que se relee antes de cada paso.

El rastro se puede limpiar. La consecuencia, no. Por eso la decisión que más
importa no es la que se toma al atacar: es la que se toma al preguntar, antes
de actuar, si esto se deshace.
