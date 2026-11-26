# Showdown Planner — Modalidades competitivas

> Formatos disponibles, criterio de legalidad, origen de las recomendaciones de sets y reglas que aplica la aplicación al montar un equipo, según el código desplegado en **https://showdownplanner.com**.

---

## 1. Principio rector: Showdown es la referencia

La legalidad en Showdown Planner **sigue al validador de Pokémon Showdown**. Un formato permite exactamente lo que permite su equivalente en Showdown:

- La banlist, las cláusulas y las reglas de equipo de cada metajuego **se importan de las definiciones de formato de Showdown** (`npm run data:formats`), no se escriben a mano.
- Los tiers de cada Pokémon por generación (OU, UUBL, Uber, LC, DOU…), sus etiquetas (Mythical, Restricted Legendary, Paradox…) y la disponibilidad de Pokémon, movimientos, objetos y habilidades ("Past", "Future", "Unobtainable") vienen de los datos de Showdown.
- Si una regla de Showdown no se sabe interpretar, el importador **no importa ese formato**, para que la app nunca diga que comprueba algo que no comprueba.

---

## 2. Estructura de un formato

Un equipo siempre se monta sobre una selección en cascada:

```
Generación → Reglamento (juego o National Dex) → Formato de combate → Metajuego → [Regulación] → [Tipo]
```

| Nivel | Ejemplos | Modelo |
|---|---|---|
| Generación | I a IX | `Generation` |
| Reglamento | Scarlet / Violet, Sword / Shield… o **National Dex** | `GameRuleset` |
| Formato de combate | Singles, Doubles | `BattleFormat` |
| Metajuego | OU, Ubers, VGC, Monotype… | `Metagame` |
| Regulación | VGC Regulation I, VGC 2019, BSS Reg… | `Regulation` |
| Tipo | Solo en Monotype | `Team.selectedType` |

Cada metajuego se crea **en todas las generaciones en las que Showdown lo define**.

---

## 3. Generaciones y reglamentos

| Gen | Reglamento principal | Mecánicas destacadas |
|---|---|---|
| IX | Scarlet / Violet | Teracristalización |
| VIII | Sword / Shield | Dinamax |
| VII | Sun / Moon (incl. Ultra Sun / Ultra Moon) | Megaevolución y movimientos Z |
| VI | X / Y (incl. Omega Ruby / Alpha Sapphire) | Megaevolución |
| V | Black / White (incl. B2 / W2) | — |
| IV | Diamond / Pearl (incl. Platinum, HGSS) | — |
| III | Ruby / Sapphire (incl. Emerald, FRLG) | — |
| II | Gold / Silver (incl. Crystal) | — |
| I | Red / Blue (incl. Yellow) | — |

**Reglamento extra: National Dex** (Gens VIII y IX). Recupera todos los Pokémon de juegos anteriores, con Megaevolución y movimientos Z. Acepta lo marcado como "Past" y "Unobtainable", igual que el *NatDex Mod* de Showdown.

### Reglas que cambian con la generación

| Aspecto | Regla |
|---|---|
| IVs máximos | 15 en Gens I–II (DVs); 31 desde Gen III |
| EVs | Máx. 252 por estadística y 510 en total (en Gens I–II se usa *Stat Exp*) |
| Habilidad y naturaleza | Desde Gen III |
| Objeto | Desde Gen II |
| Tera Type | Solo Gen IX (salvo que el formato prohíba la Teracristalización) |
| Tipos | Se usan los de la generación del formato (p. ej. Clefable es Normal antes de Gen VI) |
| Shiny | No existe en Gen I |

### Megaevoluciones y formas

- Las Megas y las formas Primal no se eligen por separado: son el Pokémon base **con su piedra u orbe** (como en Showdown). Un set cuya piedra lleva a una forma prohibida en el formato no se ofrece.
- Las **Megas clásicas** (X/Y y ORAS) y las **Primal** son legales donde Showdown las permite (Gens VI–VII y National Dex, según el formato).
- **Megas de Pokémon Legends: Z-A** (juego base y DLC *Mega Dimension*): están **importadas** (`megaOrigin = LEGENDS_ZA / MEGA_DIMENSION`), pero Showdown las marca como "Future", así que **ningún formato las permite por ahora**. Cuando Showdown las incluya en algún formato, la app las aceptará sin cambios de código: basta con volver a importar los datos.
- Las formas que solo existen con un objeto (Giratina-Origin con el Griseous Orb/Core, Zacian-Crowned con la Rusted Sword, Ogerpon con sus máscaras…) exigen ese objeto en el set.

---

## 4. Metajuegos disponibles

Definidos en `backend/prisma/seed/formats-catalog.js`. La disponibilidad exacta por generación depende de que Showdown tenga ese formato en esa generación.

### 4.1 Singles

| Metajuego | Descripción | Validadores especiales |
|---|---|---|
| **OU** | OverUsed, el tier principal de Smogon. Sin Ubers. | — |
| **UU** | UnderUsed: sin OU ni UUBL. | — |
| **RU** | RarelyUsed: sin UU ni RUBL. | — |
| **NU** | NeverUsed: sin RU ni NUBL. | — |
| **PU** | Por debajo de NU. | — |
| **Ubers** | Legendarios de caja y Pokémon demasiado fuertes para OU. | — |
| **Battle Stadium Singles** | Formato clasificatorio del juego: se llevan 6, se eligen 3, a nivel 50. Con regulaciones. | `BATTLE_STADIUM` |
| **Monotype** | Todo el equipo comparte el tipo elegido. | `MONOTYPE` |
| **Little Cup** | Solo primeras fases que aún pueden evolucionar, a nivel 5. | `LITTLE_CUP` |
| **Anything Goes** | Casi sin baneos: solo las reglas básicas de legalidad. | — |
| **National Dex OU** | OU con todos los Pokémon anteriores, Megas y movimientos Z. | `NATIONAL_DEX` |

### 4.2 Dobles

| Metajuego | Descripción | Validadores especiales |
|---|---|---|
| **VGC** | Campeonato oficial: se llevan 6, se eligen 4, a nivel 50. Con las temporadas y regulaciones que define Showdown en cada generación (p. ej. VGC 2019, o Regulation I en Gen IX). | `VGC` |
| **Doubles OU** | Tier principal de dobles de Smogon. Sin DUber. | — |
| **Doubles UU** | Sin DOU ni DBL. | — |
| **Doubles Ubers** | Dobles con legendarios. | — |
| **Battle Stadium Doubles** | Dobles clasificatorios del juego; en Gen IX usa la regulación vigente de VGC. | `BATTLE_STADIUM` |
| **National Dex Doubles** | Dobles con todos los Pokémon anteriores, Megas y movimientos Z. | `NATIONAL_DEX` |

### 4.3 Tamaño de equipo y de combate

Las reglas de equipo (`FormatRules`) se toman de Showdown: `maxteamsize`, `pickedteamsize`, nivel, Team Preview y límite de restringidos.

| Modalidad | Equipo | Se llevan al combate | Nivel | Ejemplos |
|---|---|---|---|---|
| **Singles "elige 3"** | 6 | **3** | 50 | Battle Stadium Singles |
| **Dobles "elige 4"** | 6 | **4** | 50 | VGC, Battle Stadium Doubles |
| **Equipo completo 6 contra 6 (singles)** | 6 | **6** | 100 (5 en Little Cup) | OU, UU, RU, NU, PU, Ubers, Monotype, Little Cup, Anything Goes, National Dex OU |
| **Equipo completo 6 contra 6 (dobles)** | 6 | **6** | 100 | Doubles OU, Doubles UU, Doubles Ubers, National Dex Doubles |

Notas:

- Cuando Showdown indica `pickedteamsize = Auto`, la app usa 3 en singles y 4 en dobles.
- Los formatos que ajustan el nivel (VGC a 50) **validan los sets al nivel máximo** (100), igual que Showdown, así que un Pokémon de evento de nivel 75 es válido.
- Ningún metajuego sobrescribe cuántos Pokémon se llevan al combate: los tiers de dobles de Smogon (Doubles OU, UU y Ubers, y National Dex Doubles) se juegan con los 6, como en Showdown, y solo VGC y Battle Stadium Doubles eligen 4.

---

## 5. Recomendaciones de sets

### 5.1 De dónde salen los datos

| Dato | Fuente |
|---|---|
| Sets recomendados (nombre, movimientos, habilidad, objeto, naturaleza, EVs, IVs y Tera Type) | **Smogon**, a través de los datos del proyecto **pkmn** (`pkmn.github.io/smogon/data/sets/gen{N}{tier}.json`) |
| Habilidad cuando Smogon no la indica | Deducida a partir de las **estadísticas de uso de Smogon** del formato |
| Tipos, habilidades posibles, formas, estadísticas base | **PokéAPI** |
| Tiers, banlists, learnsets, movimientos, objetos, habilidades, eventos | **Pokémon Showdown** |
| Sets editados o creados por administradores | Panel de admin (`source = CUSTOM`), y propuestas aceptadas de colaboradores |

Las importaciones son repetibles. Actualizan los sets en su sitio, **no tocan los que un admin ha editado o creado**, y los equipos guardados conservan su propia copia de cada set, así que una importación nueva nunca cambia un equipo ya guardado.

### 5.2 Qué archivos de sets usa cada metajuego

Cada metajuego tiene una lista ordenada de archivos de sets (`setSources`), de mejor a peor. Por ejemplo:

| Metajuego | `setSources` (en orden) |
|---|---|
| OU | ou → uu → ru → nu → pu → zu |
| UU | uu → ru → nu → pu → zu |
| Ubers | ubers → ou → uu → … |
| Monotype | monotype → ou → … → ubers |
| Little Cup | lc |
| National Dex OU | nationaldex → ou → … |
| VGC | vgc del año más reciente → años anteriores → doublesou |
| Doubles OU | doublesou → vgc… |
| Battle Stadium Singles | battlestadiumsingles → ubers → ou → … |

Así, un Pokémon de UU en OU puede recibir su set de UU si no tiene uno de OU. Los archivos que Smogon nunca ha publicado se excluyen.

### 5.3 Cómo se eligen y ordenan

Para cada Pokémon y formato (`formatCatalog`):

1. Se toman sus sets de los `setSources` del metajuego en esa generación.
2. **Se descartan los que no son legales en el formato**: movimiento, objeto o habilidad prohibidos, combinaciones prohibidas, piedra que lleva a una Mega prohibida o forma sin su objeto obligatorio. También los sets ocultos por un admin.
3. Se ordenan por la posición del archivo en `setSources` y, dentro de cada archivo, por el orden de Smogon (posición 0 = set principal).
4. Si no queda ningún set, el Pokémon sigue disponible (`hasSets = false`) y el usuario monta uno a mano.

**Generate Team** usa solo Pokémon con al menos un set recomendado. Puede elegir cualquiera de sus sets, aunque los primeros tienen más probabilidad.

### 5.4 Cada parte del set

| Parte | Cómo se obtiene |
|---|---|
| **Movimientos** | Los del set de Smogon (con su tipo y categoría de Showdown, necesarios para el análisis). Cuando Smogon da varias opciones para un hueco, se toma la primera, que es la principal. Lo mismo vale para la habilidad, el objeto, la naturaleza, el Tera Type, los EVs y los IVs. |
| **Habilidad** | La del set de Smogon. Si no la indica (`abilityInferred`): **ONLY**, la única posible en esa generación; si hay varias, **USAGE**, la más usada según las estadísticas de Smogon para el formato; si no hay estadísticas, **FIRST**, la primera legal. Se evita una habilidad prohibida en los formatos donde se ofrece el set. En Gens I–II no hay habilidades. |
| **Objeto** | El del set de Smogon. |
| **Naturaleza** | La del set de Smogon (desde Gen III). |
| **EVs / IVs** | Los del set de Smogon (EVs 0 e IVs máximos donde no los indica). En Gens I–II los valores se pasan a la escala de DVs (0–15). Si el set lleva Hidden Power, los IVs se ajustan al tipo, como exige Showdown (salvo desde Gen VII a nivel 100, donde los Bottle Caps lo permiten). |
| **Rol** | No viene de Smogon: se deduce del propio set (movimientos, EVs, objeto). |
| **Tera Type** | El del set (solo Gen IX). Si el formato prohíbe la Teracristalización, se avisa de que se ignora. |
| **Shiny forzado por evento** | Si un movimiento solo se obtiene de eventos que siempre fueron shiny (o nunca), el set queda marcado y el Pokémon será (o no será) shiny independientemente de la tirada. |

### 5.5 Sets hechos a mano

El editor (`GET /api/pokemon/:id/options`) solo ofrece lo que ese Pokémon puede tener en el formato: habilidades legales de esa generación, movimientos de su learnset (incluidos los heredados de preevoluciones y de la forma base), objetos existentes en esa generación, naturalezas y Tera Types. Al guardar, el set se valida otra vez como lo haría Showdown (ver §6.3).

---

## 6. Reglas y validaciones al montar un equipo

La validación está en `shared/rules/` y la ejecutan **el navegador** (para avisar en vivo) y **el servidor** (antes de guardar, sin fiarse del navegador). Los errores llevan un código: `POKEMON`, `SIZE`, `DUPLICATE_POKEMON`, `DUPLICATE_ITEM`, `SET`, `CLAUSE`, `SPECIAL` o `MECHANIC`.

### 6.1 Legalidad de cada Pokémon

En este orden:

1. **Disponibilidad en el reglamento**: el Pokémon debe existir en esa generación y juego. Lo marcado como "Past" solo entra en National Dex; lo marcado como "Illegal" o "Future", en ninguno.
2. **Banlist del metajuego**: por Pokémon (con o sin todas sus formas), por tier (p. ej. OU prohíbe "Uber"), por etiqueta (p. ej. "Mythical") o por combinación. `UNBAN` permite excepciones y `RESTRICT` cuenta para el límite de restringidos.
3. **Validadores especiales** del metajuego (§6.5).
4. Si el set lo megaevoluciona, **la Mega también tiene que ser legal**.

### 6.2 Tamaño y duplicados

| Regla | Comportamiento |
|---|---|
| Tamaño | El equipo guardado debe tener exactamente `teamSize` Pokémon. Mientras se monta solo se avisa si se pasa. |
| **Species Clause** | No puede haber dos Pokémon de la misma especie (mismo número de la National Dex, aunque sean formas distintas). |
| **Item Clause** | Donde aplica, dos Pokémon no pueden llevar el mismo objeto. |
| Restringidos | En VGC y Battle Stadium, no más de `restrictedLimit` Pokémon restringidos por regulación. |

### 6.3 Validación de cada set

- Movimientos, objeto y habilidad no prohibidos en el formato, ni combinaciones prohibidas en un mismo Pokémon.
- Objeto obligatorio para las formas que lo necesitan.
- Para sets hechos a mano o importados de Showdown, la misma comprobación que el validador de Showdown: el movimiento está en el learnset (con su origen: nivel, MT, huevo, tutor, evento…), respeta el **Min Source Gen** (en Gen IX solo movimientos de Gen IX salvo en National Dex; VGC fija 9), la habilidad existe en esa generación (sin habilidad oculta antes de Gen V), los EVs e IVs están dentro de los límites y los Pokémon que solo se obtienen por evento cumplen su nivel, IVs, naturaleza, habilidad y shiny.

### 6.4 Cláusulas

Se activan por metajuego según las reglas de Showdown. Las que el teambuilder comprueba (`enforced`):

| Cláusula | Efecto |
|---|---|
| Species Clause | Sin especies repetidas |
| Item Clause | Sin objetos repetidos |
| Sleep Moves Clause | Prohíbe movimientos que duermen (Spore, Yawn…) |
| Gravity Sleep Clause | Prohíbe combinar Gravity con movimientos de sueño que dependen de ella |
| OHKO Clause | Prohíbe Fissure, Guillotine, Horn Drill y Sheer Cold |
| Evasion Clause / Evasion Moves / Items / Abilities | Prohíbe subir la evasión (Double Team, Minimize, Bright Powder, Lax Incense, Sand Veil, Snow Cloak…) |
| Accuracy Moves Clause | Prohíbe movimientos que bajan la precisión |
| Accuracy Trap Clause | Prohíbe combinar una bajada de precisión garantizada con un movimiento o habilidad de atrapar |
| Gems Clause | Prohíbe las gemas |
| One Baton Pass Clause | Solo un Pokémon con Baton Pass |
| Baton Pass Clause | Solo un Pokémon con Baton Pass, sin pasar a la vez Velocidad y otra estadística |
| Baton Pass Stat / One Boost Passer / Speed Pass | No se modelan: donde aplican, no se ofrecen sets con Baton Pass |
| Same Type Clause | Todo el equipo comparte un tipo |

Las que solo afectan al combate se muestran como información, pero no bloquean el equipo: Sleep Clause, Freeze Clause, Endless Battle Clause, Terastal Clause, Dynamax Clause y Mega Rayquaza Clause. Si el formato prohíbe la Teracristalización, los Tera Types se ignoran y se avisa.

### 6.5 Validadores especiales

| Validador | Regla |
|---|---|
| `VGC` | Obliga a elegir regulación y aplica el límite de restringidos. |
| `BATTLE_STADIUM` | Igual: regulación (si la hay) y límite de restringidos. |
| `LITTLE_CUP` | Solo Pokémon que pueden evolucionar y no tienen preevolución, juzgado en la generación del formato (Pikachu vale en Gen I, antes de que existiera Pichu). |
| `MONOTYPE` | Obliga a elegir un tipo y todos los Pokémon (y sus Megas) deben tenerlo. |
| `NATIONAL_DEX` | Acepta lo "Past" y "Unobtainable". |

### 6.6 Al guardar

1. El servidor reconstruye el equipo desde la base de datos (Pokémon, sets recomendados por id o sets hechos a mano revalidados).
2. Ejecuta toda la validación anterior. Si algo falla, responde 400 con la lista de problemas.
3. Canjea los tickets shiny (uno por guardado, válidos 7 días, ligados al Pokémon, la generación y el usuario).
4. Calcula la **Team Score** en el servidor y guarda la versión.
5. Comprueba el límite de equipos del rango (BASIC y PREMIUM: 3; CONTRIBUTOR: 20; MODERATOR: 50; ADMIN: sin límite).

### 6.7 Importar desde Showdown

`POST /api/pokemon/import` lee texto del teambuilder de Showdown, resuelve especies, formas, Megas (por la piedra) y Hidden Power, y valida cada set con las reglas del formato elegido. Límites: 20 por minuto y 200 por hora por IP.

---

## 7. Pendiente / próximas mejoras

- **Megas de Legends: Z-A y Mega Dimension**: importadas, pero no legales en ningún formato hasta que Showdown las asigne.
- **Validación de sets: casos que Showdown rechaza y la app aún no detecta**:
  - movimientos huevo incompatibles entre sí (sin una única cadena de crianza) o en Pokémon que no pueden criar;
  - movimientos de evento combinados de eventos distintos, o con una habilidad, naturaleza, IVs o Poké Ball que el evento no tenía; movimientos de Pokémon solo de evento que sus eventos nunca tuvieron;
  - incompatibilidades de movimientos de Dream World y de transferencias de Virtual Console / Let's Go;
  - movimientos de nivel por encima del nivel del formato (p. ej. Little Cup a nivel 5);
  - preevoluciones que evolucionan solo en otra región y formas que solo heredan movimientos huevo;
  - límite de Sketch para movimientos de evento (Smeargle);
  - algunas habilidades ocultas combinadas con movimientos de generaciones sin ellas.
- **Cláusulas de Baton Pass avanzadas** (Baton Pass Stat, One Boost Passer, Speed Pass): pendientes de modelar. Ahora se evita ofrecer sets con Baton Pass.
- **Sets que faltan**: algunos archivos de sets (p. ej. ciertos tiers de dobles o temporadas de VGC aún no publicadas) no existen en Smogon. Los Pokémon de esos formatos sin set se montan a mano.
