# Tutorial Minecraft 1.21.11: Intro Cinematica + NPC Interattivi

---

## PARTE 1: INTRO CINEMATICA CON VOICEOVER

### ✨ Cosa impareremo
- Creare una cinematica con movimenti di camera fluidi
- Sincronizzare il voiceover (audio) con i movimenti
- Creare uno spettacolo professionale

---

### STEP 1: Preparare il Mondo

1. **Crea un nuovo mondo** in Modalità Creativa
2. **Attiva i Comandi**: Pausa → Opzioni → Visibili più avanti nella schermata di creazione
3. **Teleportati in un'area vuota** (almeno 100 blocchi da altre strutture)
4. **Costruisci lo "stage"** dove avverrà la cinematica
   - Usa blocchi decorativi
   - Crea altura, alberi, npc, quello che vuoi mostrare

**Esempio di area semplice:**
```
Piazza centrale 50x50 con:
- Monumento al centro
- Torcie decorative
- Prato liscio
```

---

### STEP 2: Capire i Comandi di Telecamera

In Minecraft 1.21.11 usiamo **ArmorStand** invisibili come punti di vista.

**Comando base - Teleport istantaneo del giocatore:**
```
/execute at @e[name=camera_point_1] run tp @s @s
```

**Comando fluido - Animazione della camera (2-5 secondi):**
```
/execute in minecraft:overworld run tp @s 100 64 100 45 0
/execute in minecraft:overworld run tp @s 110 70 120 90 15 1t
```

**Spiegazione dei numeri:**
```
/tp [giocatore] [X] [Y] [Z] [YAW-rotazione] [PITCH-inclinazione]
/tp @s 100 64 100 45 0
         X   Y  Z    angolo_orizzontale angolo_verticale
```

---

### STEP 3: Creare Punti di Vista con ArmorStand

Questi saranno i **punti di camera** del tuo video.

**1. Crea il primo punto di vista:**
```
/summon armor_stand 100 64 100 {Invisible:1b,NoBasePlate:1b,NoGravity:1b,Rotation:[45.0f,0.0f],Tags:["camera_point"]}
```

**2. Crea altri punti (modifica coordinate):**
```
/summon armor_stand 110 70 120 {Invisible:1b,NoBasePlate:1b,NoGravity:1b,Rotation:[90.0f,15.0f],Tags:["camera_point"]}
/summon armor_stand 120 75 100 {Invisible:1b,NoBasePlate:1b,NoGravity:1b,Rotation:[180.0f,-30.0f],Tags:["camera_point"]}
```

**Come scegliere le coordinate:**
- Usa `/tp @s` per posizionarti manualmente
- Guarda il chat per le tue coordinate
- Copia quelle coordinate nel comando

---

### STEP 4: Creare la Sequenza Cinematica

Ora creiamo una **funzione** che esegue tutta la cinematica.

**1. Crea una cartella:**
```
Vai nella tua cartella del mondo:
.\world\datapacks\cinematica\data\cinematica\function\
```

**2. Crea il file `intro.mcfunction`:**
```mcfunction
# INTRO CINEMATICA - 15 secondi totali

# 0-3 secondi: Inquadratura di partenza (statica)
execute if score tempo timer matches 0 run title @a times 0 60 0
execute if score tempo timer matches 0 run tp @a @s

# 3-8 secondi: Movimento verso il monumento (zoom in)
execute if score tempo timer matches 60..160 run tp @a 100 64 100 45 0
execute if score tempo timer matches 60..160 run tp @a 105 68 105 50 -5 1t

# 8-13 secondi: Rotazione attorno al monumento
execute if score tempo timer matches 160..260 as @a run tp @s ~0.5 ~0 ~-0.3 45 0

# 13-15 secondi: Zoom finale e transizione
execute if score tempo timer matches 260..300 run tp @a 110 75 110 90 -15 1t
execute if score tempo timer matches 300 run title @a times 0 0 20
execute if score tempo timer matches 300 run title @a subtitle {"text":"Benvenuto nel nostro mondo!","color":"gold"}

# Avanti
scoreboard players add tempo timer 1
execute if score tempo timer matches 300.. run function cinematica:start_world
```

**3. Crea il file `load.json`:**
```
.\world\datapacks\cinematica\data\minecraft\tags\function\load.json
```

Contenuto:
```json
{
  "values": [
    "cinematica:start_intro"
  ]
}
```

---

### STEP 5: Aggiungere il Voiceover

**Opzione A: Con Resource Pack (Consigliato)**

1. **Scarica Audacity** (gratuito, audacity.com)
2. **Registra la tua voce** (File → Nuova → Registra)
3. **Esporta in formato OGG:**
   - File → Esporta → Esporta come OGG
   - Salva come `intro.ogg`

4. **Crea la cartella:** 
   ```
   resource_pack\assets\minecraft\sounds\voice\
   ```

5. **Aggiungi il file `sounds.json`:**
   ```json
   {
     "voice.intro": {
       "sounds": [
         "voice/intro"
       ],
       "volume": 1.0
     }
   }
   ```

6. **Nel tuo `.mcfunction` aggiungi:**
   ```
   execute if score tempo timer matches 0 run playsound voice.intro record @a 100 64 100 1.0 1.0
   ```

**Opzione B: Semplice (Usando comandi)**
```
# Nel tuo function file:
execute if score tempo timer matches 0 run say [VOICEOVER] Benvenuti in questo incredibile mondo!
```

---

### STEP 6: Sincronizzazione Audio-Cinematica

**Tempistica - Come funziona:**
- Minecraft gira a **20 tick al secondo**
- Se vuoi sincronizzare al secondo 3, usa: `matches 60` (3 secondi × 20)

**Tabella di conversione rapida:**
```
Tempo desiderato  →  Valore del matcher
1 secondo        →  20 tick
2 secondi        →  40 tick
3 secondi        →  60 tick
5 secondi        →  100 tick
10 secondi       →  200 tick
15 secondi       →  300 tick
```

**Esempio completo di sincronizzazione:**
```mcfunction
# Secondo 0: Titolo d'apertura + Suono
execute if score tempo timer matches 0 run title @a title {"text":"LA NOSTRA STORIA","bold":true,"color":"gold"}
execute if score tempo timer matches 0 run playsound voice.intro record @a 100 64 100

# Secondo 3: Camera si muove, suono continua
execute if score tempo timer matches 60 run title @a subtitle {"text":"Capitolo 1: L'Inizio","color":"white"}

# Secondo 7: Cambio inquadratura
execute if score tempo timer matches 140 run tp @a 110 70 120 90 -10 1t

# Secondo 12: Effetto finale
execute if score tempo timer matches 240 run effect give @a minecraft:slowness 3 1 true
```

---

### STEP 7: Attivare la Cinematica

**Nel tuo mondo, esegui:**
```
/function cinematica:intro
```

**Oppure crea un pulsante:**
1. Piazza un `Blocco di comando` (Creative mode)
2. Clicca destro
3. Incolla: `/function cinematica:intro`
4. Scegli "Modalità Always Active"
5. Piazza un lever sopra il blocco

---

### Tips Utili per Intro Cinematiche

✅ **Movimento fluido:** Usa sempre `1t` alla fine del comando `/tp`
✅ **Nascondi l'interfaccia:** Usa `/gamerule showDeathMessages false`
✅ **Crea suspense:** Usa effetti particella
✅ **Fade in/out:** Usa i comandi `title` e `subtitle`
✅ **Musica di sottofondo:** Usa `/playsound` insieme al voiceover

---

---

## PARTE 2: NPC MOBILI E INTERATTIVI CON TYPEWRITER

### ✨ Cosa impareremo
- Creare un NPC realistico con armatura stand
- Animare il movimento fluido
- Effetto "typewriter" per il dialogo
- Rendere interattivo (clicca per parlare)

---

### STEP 1: Creare l'NPC Base

**Comando per creare un NPC semplice:**
```
/summon armor_stand 100 64 100 {Invisible:0b,NoBasePlate:1b,NoGravity:1b,ShowArms:1b,ArmorItems:[{id:"minecraft:diamond_boots",Count:1b},{id:"minecraft:diamond_leggings",Count:1b},{id:"minecraft:diamond_chestplate",Count:1b},{id:"minecraft:player_head",Count:1b,tag:{SkullOwner:"Steve"}}],Tags:["npc","npc_main"],PersistenceRequired:1b,CustomName:'{"text":"Guida del Mondo","color":"aqua","bold":true}',CustomNameVisible:1b}
```

**Spiegazione:**
- `Invisible:0b` = visibile (1b = invisibile)
- `NoBasePlate:1b` = no piedistallo
- `NoGravity:1b` = non cade
- `ShowArms:1b` = mostra le braccia
- `ArmorItems` = abiti (boots, leggings, chestplate, testa)
- `Tags` = etichette per identificarlo
- `CustomName` = nome sopra l'NPC
- `SkullOwner` = testa di un giocatore (cambia "Steve" con il nome che vuoi)

**Teste disponibili di giocatori famosi:**
```
"Steve", "Alex", "Notch", "Herobrine", "Enderman", "Creeper"
```

---

### STEP 2: Armatura Personalizzata

**Crea NPC con diversi stili:**

**NPC Guerriero:**
```
/summon armor_stand 100 64 100 {NoBasePlate:1b,NoGravity:1b,ShowArms:1b,ArmorItems:[{id:"minecraft:iron_boots",Count:1b},{id:"minecraft:iron_leggings",Count:1b},{id:"minecraft:iron_chestplate",Count:1b},{id:"minecraft:iron_helmet",Count:1b}],Tags:["npc"],CustomName:'{"text":"Guerriero del Regno","color":"red"}',CustomNameVisible:1b}
```

**NPC Mago:**
```
/summon armor_stand 100 64 100 {NoBasePlate:1b,NoGravity:1b,ShowArms:1b,ArmorItems:[{id:"minecraft:diamond_boots",Count:1b},{id:"minecraft:diamond_leggings",Count:1b},{id:"minecraft:blue_dye",Count:1b},{id:"minecraft:player_head",Count:1b,tag:{SkullOwner:"Alex"}}],HandItems:[{id:"minecraft:blaze_rod",Count:1b},{}],Tags:["npc"],CustomName:'{"text":"Mago Supremo","color":"blue","bold":true}',CustomNameVisible:1b}
```

---

### STEP 3: Movimento Fluido dell'NPC

**Creiamo una funzione per far camminare l'NPC:**

**File: `npc_walk.mcfunction`**
```mcfunction
# Movimento dell'NPC su un percorso
# L'NPC cammina fra 4 punti

# Punti di percorso
# Punto 1: 100 64 100
# Punto 2: 120 64 100
# Punto 3: 120 64 80
# Punto 4: 100 64 80

# Se la struttura dati non esiste, inizializza
execute at @e[tag=npc_main] unless data entity @s WalkCounter run data merge entity @s {WalkCounter:0}

# Incrementa il contatore
scoreboard players add @e[tag=npc_main] walk_counter 1

# Tratto 1→2: 40 blocchi (40 tick per movimento lento)
execute if entity @e[tag=npc_main,scores={walk_counter=0..40}] run tp @e[tag=npc_main] ^0.5 ^ ^ 0 0

# Tratto 2→3: 20 blocchi verso sud
execute if entity @e[tag=npc_main,scores={walk_counter=40..60}] run tp @e[tag=npc_main] ^ ^ ^-0.5 0 0

# Tratto 3→4: 20 blocchi verso ovest
execute if entity @e[tag=npc_main,scores={walk_counter=60..80}] run tp @e[tag=npc_main] ^-0.5 ^ ^ 0 0

# Tratto 4→1: 20 blocchi verso nord
execute if entity @e[tag=npc_main,scores={walk_counter=80..100}] run tp @e[tag=npc_main] ^ ^ ^0.5 0 0

# Reset il contatore
execute if entity @e[tag=npc_main,scores={walk_counter=100..}] run scoreboard players set @e[tag=npc_main] walk_counter 0
```

---

### STEP 4: Effetto Typewriter (Testo Lettera per Lettera)

**Questo è il cuore dell'interattività!**

**File: `npc_typewriter.mcfunction`**
```mcfunction
# Sistema di typewriter per l'NPC

# Quando un giocatore clicca su un blocco interattivo
execute as @a[distance=..5] at @s if score @s clicked_npc matches 1 run function npc_typewriter:start_dialogue

# Dialogo - Lettera per lettera

# Definisci il numero di messaggi nel dialogo
scoreboard objectives add dialogue_progress dummy

# Messaggio 1 (secondi 0-3)
execute if score dialogue_progress matches 0..60 run title @a actionbar "B"
execute if score dialogue_progress matches 0..60 run playsound ui.button.click neutral @a

execute if score dialogue_progress matches 20..80 run title @a actionbar "Be"
execute if score dialogue_progress matches 40..100 run title @a actionbar "Ben"
execute if score dialogue_progress matches 60..120 run title @a actionbar "Benv"
execute if score dialogue_progress matches 80..140 run title @a actionbar "Benve"
execute if score dialogue_progress matches 100..160 run title @a actionbar "Benven"
execute if score dialogue_progress matches 120..180 run title @a actionbar "Benvenut"
execute if score dialogue_progress matches 140..200 run title @a actionbar "Benvenuto"

# Pausa e poi secondo messaggio
execute if score dialogue_progress matches 200..260 run title @a actionbar "Benvenuto nel nostro mondo!"

# Incrementa il progresso
scoreboard players add dialogue_progress dummy 1

# Reset dopo il dialogo completo
execute if score dialogue_progress matches 300.. run scoreboard players set dialogue_progress dummy -1
```

---

### STEP 5: Sistema di Interazione (Click sul NPC)

**Quando clicchi sull'NPC, attiva il dialogo!**

**File: `npc_click.mcfunction`**
```mcfunction
# Esegui ogni tick

# Se un giocatore si avvicina all'NPC (entro 5 blocchi)
execute as @a at @e[tag=npc_main,distance=..5] run function npc_click:check_interaction

# Nel file check_interaction.mcfunction:
# Aggiungi un trinket da inventario quando sei vicino
# Oppure usa un sistema di raycast più avanzato
```

**Metodo semplice: Usa un pulsante attorno all'NPC:**

1. Piazza un `Bottone di Pietra` davanti all'NPC
2. Collegalo a un `Blocco di Comando` con una **Redstone Wire**
3. Nel blocco di comando incolla:
```
/function npc:dialogue_start
```

---

### STEP 6: Dialogo Completo con Typewriter

**File: `dialogue_start.mcfunction` - Versione avanzata**
```mcfunction
# DIALOGO COMPLETO CON TYPEWRITER
# Sincronizzato perfettamente

# Reset il sistema
scoreboard players set @s text_index 0
scoreboard players set @s tick_delay 0

# Esegui il typewriter
function npc:typewriter_main
```

**File: `typewriter_main.mcfunction`**
```mcfunction
# Parametri
# @s = giocatore che sta vedendo il dialogo

# Array di messaggi (simulato con scoreboard):
# Messaggio 1: "Ciao, sono il Guardiano"
# Messaggio 2: "Ti insegnerò i segreti"

# Digita il primo messaggio
execute if score @s text_index matches 0 run title @s actionbar ""
execute if score @s text_index matches 0 run title @s subtitle {"text":"Ciao, sono il Guardiano...","color":"aqua"}

execute if score @s text_index matches 1 run title @s actionbar "C"
execute if score @s text_index matches 2 run title @s actionbar "Ci"
execute if score @s text_index matches 3 run title @s actionbar "Cia"
execute if score @s text_index matches 4 run title @s actionbar "Ciao"
execute if score @s text_index matches 5 run title @s actionbar "Ciao,"
execute if score @s text_index matches 6 run title @s actionbar "Ciao, "
execute if score @s text_index matches 7 run title @s actionbar "Ciao, s"
execute if score @s text_index matches 8 run title @s actionbar "Ciao, so"
execute if score @s text_index matches 9 run title @s actionbar "Ciao, son"
execute if score @s text_index matches 10 run title @s actionbar "Ciao, sono"
execute if score @s text_index matches 11 run title @s actionbar "Ciao, sono "
execute if score @s text_index matches 12 run title @s actionbar "Ciao, sono i"
execute if score @s text_index matches 13 run title @s actionbar "Ciao, sono il"
execute if score @s text_index matches 14 run title @s actionbar "Ciao, sono il "
execute if score @s text_index matches 15 run title @s actionbar "Ciao, sono il G"
execute if score @s text_index matches 16 run title @s actionbar "Ciao, sono il Gu"
execute if score @s text_index matches 17 run title @s actionbar "Ciao, sono il Gua"
execute if score @s text_index matches 18 run title @s actionbar "Ciao, sono il Guar"
execute if score @s text_index matches 19 run title @s actionbar "Ciao, sono il Guard"
execute if score @s text_index matches 20 run title @s actionbar "Ciao, sono il Guardi"
execute if score @s text_index matches 21 run title @s actionbar "Ciao, sono il Guardia"
execute if score @s text_index matches 22 run title @s actionbar "Ciao, sono il Guardian"
execute if score @s text_index matches 23 run title @s actionbar "Ciao, sono il Guardiano"

# Pausa di 40 tick
execute if score @s text_index matches 24..40 run title @s actionbar {"text":"Ciao, sono il Guardiano","color":"aqua"}

# Transizione al messaggio 2
execute if score @s text_index matches 41 run title @s subtitle {"text":"Ti insegnerò i segreti...","color":"gold"}
execute if score @s text_index matches 41 run title @s actionbar ""

# Digita il secondo messaggio
execute if score @s text_index matches 42 run title @s actionbar "T"
execute if score @s text_index matches 43 run title @s actionbar "Ti"
execute if score @s text_index matches 44 run title @s actionbar "Ti "
execute if score @s text_index matches 45 run title @s actionbar "Ti i"
execute if score @s text_index matches 46 run title @s actionbar "Ti in"
execute if score @s text_index matches 47 run title @s actionbar "Ti ins"
execute if score @s text_index matches 48 run title @s actionbar "Ti inse"
execute if score @s text_index matches 49 run title @s actionbar "Ti inseg"
execute if score @s text_index matches 50 run title @s actionbar "Ti insegn"
execute if score @s text_index matches 51 run title @s actionbar "Ti insegna"
execute if score @s text_index matches 52 run title @s actionbar "Ti insegner"
execute if score @s text_index matches 53 run title @s actionbar "Ti insegnare"
execute if score @s text_index matches 54 run title @s actionbar "Ti insegnerò"
execute if score @s text_index matches 55 run title @s actionbar "Ti insegnerò "
execute if score @s text_index matches 56 run title @s actionbar "Ti insegnerò i"
execute if score @s text_index matches 57 run title @s actionbar "Ti insegnerò i "
execute if score @s text_index matches 58 run title @s actionbar "Ti insegnerò i s"
execute if score @s text_index matches 59 run title @s actionbar "Ti insegnerò i se"
execute if score @s text_index matches 60 run title @s actionbar "Ti insegnerò i seg"
execute if score @s text_index matches 61 run title @s actionbar "Ti insegnerò i segr"
execute if score @s text_index matches 62 run title @s actionbar "Ti insegnerò i segre"
execute if score @s text_index matches 63 run title @s actionbar "Ti insegnerò i segret"
execute if score @s text_index matches 64 run title @s actionbar "Ti insegnerò i segreti"

# Pausa finale
execute if score @s text_index matches 65..80 run title @s actionbar {"text":"Ti insegnerò i segreti","color":"gold"}

# Incrementa l'indice
scoreboard players add @s text_index 1

# Reset
execute if score @s text_index matches 81.. run scoreboard players set @s text_index -1
```

---

### STEP 7: Metti Tutto Insieme!

**Crea la struttura delle funzioni:**
```
Cartella del mondo > datapacks > npc > data > npc > function >
├── npc_spawn.mcfunction      (creare NPC)
├── npc_walk.mcfunction       (movimento)
├── dialogue_start.mcfunction (inizia dialogo)
└── typewriter_main.mcfunction (typewriter)
```

**File: `npc_spawn.mcfunction` - Esegui all'inizio**
```mcfunction
# Crea l'NPC
summon armor_stand 100 64 100 {Invisible:0b,NoBasePlate:1b,NoGravity:1b,ShowArms:1b,ArmorItems:[{id:"minecraft:diamond_boots",Count:1b},{id:"minecraft:diamond_leggings",Count:1b},{id:"minecraft:diamond_chestplate",Count:1b},{id:"minecraft:player_head",Count:1b,tag:{SkullOwner:"Steve"}}],Tags:["npc","npc_main"],PersistenceRequired:1b,CustomName:'{"text":"Guida del Mondo","color":"aqua","bold":true}',CustomNameVisible:1b}

# Crea gli scoreboard
scoreboard objectives add walk_counter dummy
scoreboard objectives add text_index dummy

# Messaggietto iniziale
say NPC creato con successo!
```

**Esegui nel gioco:**
```
/function npc:npc_spawn
```

---

### STEP 8: Aggiungi Interattività con Pressione Pulsante

**Piazza un blocco interattivo vicino all'NPC:**

1. **Blocco di Pressione di Pietra** davanti all'NPC
2. **Blocco di Comando** sopra con redstone
3. Nel blocco scrivi:
```
/function npc:dialogue_start
```
4. Scegli modalità **Always Active** dal menu

**Quando calpesti il blocco → DIALOGO ATTIVATO! 🎬**

---

### STEP 9: Animazioni Aggiuntive

**Rotazione della testa:**
```mcfunction
# L'NPC ruota la testa verso il giocatore
execute as @e[tag=npc_main] at @a[distance=..10] run data merge entity @e[tag=npc_main,distance=..10] {Rotation:[90f,0f]}
```

**Effetti visivi durante il dialogo:**
```mcfunction
# Particelle magiche
execute at @e[tag=npc_main] run particle end_rod ~ ~1.5 ~ 0.3 0.3 0.3 0.1 5

# Effetto di luce
effect give @e[tag=npc_main] glowing 3 0 true
```

**Suono al completamento del dialogo:**
```mcfunction
execute if score @s text_index matches 80 run playsound entity.player.levelup neutral @s
```

---

### Tips Finali per NPC Professionali

✅ **Postura realistica:** Modifica i dati dell'armor stand (es. ruota le braccia)
✅ **Nome colorato:** Usa codici colore nel `CustomName`
✅ **Multipli NPC:** Usa tag diversi (`npc_guerrier`, `npc_mago`, ecc.)
✅ **Pause tra messaggi:** Aggiungi numeri "vuoti" nel typewriter
✅ **Suoni sincronizzati:** `playsound` a ogni lettera o parola
✅ **Effetti particella:** Aggiungi `/particle` per magia e atmosfera
✅ **Condizionali:** Usa `if @s[nbt={tags:["npc_main"]}]` per logica

---

## SCHEMA VELOCE: Come Avviare Tutto

### Per la Cinematica:
1. ✅ Copia i dati in `/datapacks/`
2. ✅ Esegui `/function cinematica:intro`
3. ✅ Aggiungi voiceover con `.ogg`

### Per l'NPC:
1. ✅ Copia i dati in `/datapacks/`
2. ✅ Esegui `/function npc:npc_spawn`
3. ✅ Piazza un pulsante davanti
4. ✅ Clicca il pulsante = Dialogo attivato!

---

**Buon divertimento! 🎮✨**
