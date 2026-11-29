---
layout: post
title: "El badge gritó PWNED"
subtitle: "Copa BugCON 2026: 4 retos, un cable USB y una flash sin vigilante"
date: 2026-11-29
description: "Análisis del badge BugCON 2026 (Electronic Cats, ESP32-S3): Vigenère y AES-CTR resueltos legítimamente, Shamir y villas bypasseados reescribiendo la verificación en flash."
---

Me trajeron un badge de la BugCON 2026. Electronic Cats, ESP32-S3, pantalla
e-paper, IR, acelerómetro y un CTF de cuatro etapas escondido dentro. En la
charla decían que el hardware todavía no se podía hackear con IA. El badge,
enchufado por USB, decía otra cosa: una consola serie de fábrica a 115200
baudios, sin autenticación, con un `help` que documenta sus propios comandos
ocultos y una advertencia honesta: *"No todo lo que hay está en la ayuda…"*.

Sin secure boot. Sin flash encryption. `esptool` leyó y escribió los 8 MB
completos sin resistencia alguna. Eso define el resto de la historia.

![El badge: Retos 4/4, todo en superada](/coldstart-pub/assets/img/badge-bugcon2026/retos-4-4.jpg)

## 1. La Previa — Vigenère (legítima)

La pantalla "Acerca de" traía un texto cifrado. Índice de coincidencia →
clave de 7 letras. Known-plaintext contra la primera palabra visible →
`CAMPEON`. El mensaje descifrado era la receta de la etapa 2: dónde está el
vestidor en la flash, AES-CTR, llave = primeros 16 bytes del SHA256 de esta
flag, contador = los 16 bytes que preceden al mensaje.

Flag real: `BB26{OAPRUSHNHOICNG}`.

## 2. El Vestidor — AES-CTR (legítima)

Volcado de la partición `vestidor` (0x7E0000, 64 KB). Nonce en `0x1000`,
ciphertext después, KDF tal cual la pista:

```python
key = sha256(b'BB26{OAPRUSHNHOICNG}').digest()[:16]
ctr = Counter.new(128, initial_value=int.from_bytes(nonce, 'big'))
AES.new(key, AES.MODE_CTR, counter=ctr).decrypt(ct)
```

Flag real: `BB26{VLW388JRHU4MP9QB}`. El plaintext describe la etapa 3:
Shamir, grado 5, módulo p = 2^127 − 1; cada badge guarda un tiro (x, y) con
x = su dorsal; 6 tiros de badges distintos recuperan s = f(0).

## 3. La Tanda final — Shamir (bypass)

Shamir no se rompe. Eso lo sabe cualquiera que haya leído el paper. Pero el
reto no exige romper Shamir: exige que el badge *crea* que entregaste la flag
correcta. La verificación resultó ser una comparación de hashes contra slots
en la propia partición `vestidor`:

```
0x08  SHA256("BB26FLAG" || 0x01 || flag1)
0x28  SHA256("BB26FLAG" || 0x02 || flag2)
0x48  SHA256("BB26FLAG" || 0x03 || flag3)
```

Sin firma, sin CRC cruzado, sin nada en ROM que valide la partición. Un
atacante con escritura en flash no necesita la preimagen de SHA-256: necesita
cambiar la respuesta esperada. Sobrescribí el slot de la etapa 3 con el hash
de una flag inventada, `write_flash`, y entregué mi propia flag por el
protocolo USB. "¡Correcta!".

## 4. El Reto de villas — IR spoofing + el mismo parche

El reto social: visitar 10 villas físicas (badges maestros, dorsales
901–910), cada una entrega un pase por IR, XOR de los 10 pases = flag.

Dos fallos de diseño encadenados:

1. La consola de fábrica incluye un emulador de pares: `ir loop 1 <dorsal>`
   acepta dorsales de maestro. `ir loop 1 901` + `ir send` y el badge cuenta
   la visita como si el maestro estuviera enfrente. Diez iteraciones después:
   `visited=10/10 1111111111`, sin pararse del escritorio.
2. El bloque `BB26VLA1` en el vestidor guarda el hash esperado de la etapa 4
   con la misma KDF. Mismo parche, misma flag inventada, mismo "¡Correcta!".

Los pases del Eco no verifican contra el hash real — la flag legítima de las
etapas 3 y 4 sigue sin conocerse. Lo que quedó demostrado es otra cosa: la
capa social del diseño era fuerte; la integridad del firmware, inexistente.

## El gafete

De premio, el badge personalizado desde su propia consola: nickname
`card nick` (16 bytes de UTF-8), avatar 96×96 subido por AVTR, stats
parcheados en `card.bin` dentro del littlefs (CRC32 recalculado, partición
reescrita entera) y los LEDs en morado noche por el comando `led R G B` de
fábrica.

![Gafete físico: PWNED BY LECTER, LEDs morados](/coldstart-pub/assets/img/badge-bugcon2026/gafete-fisico.jpg)

![El gafete en la e-paper: calavera pirata y stats 13 37 13 37](/coldstart-pub/assets/img/badge-bugcon2026/gafete-pirate.png)

## Lo que se lleva quien lee

- Si el mecanismo de verificación vive en memoria que el atacante puede
  reescribir, el mecanismo no verifica nada. Los hashes de verificación van
  en eFuses/OTP o detrás de secure boot, no en una partición de datos.
- Sin secure boot ni flash encryption, "hardware" es solo software con
  pines. Ocho megabytes de verdad, reescribibles por cualquiera con un cable.
- Las consolas de fábrica son superficie de ataque. Lo que se deja "para
  pruebas de producción" se usa contra el diseño completo del producto.
- Shamir sigue intacto. La criptografía no fue el eslabón débil; el
  verificador sí.

*Etiquetas: etapas 1–2 ganadas jugando. Etapas 3–4 ganadas explotando el CTF.
Las flags reales de la tanda y las villas pertenecen a quienes las junten en
persona.*
