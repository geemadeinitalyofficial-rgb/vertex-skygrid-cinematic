# 🎬 Tutorial: Intro Cinematic + Voiceover + NPC Typewriter
## Minecraft 1.21.11 - Per Principianti

---

## PARTE 1: INTRO CINEMATICA CON VOICEOVER

### Cosa ti servirà:
- **World Edit** (per costruire rapido)
- **Citizens2** O **Modelengine** (per NPC)
- **AudioPlayer** o **SoundManager** (per l'audio)
- Una **registrazione audio** (voiceover già fatto)
- **Commandblocks** e **datapacks** OPPURE **script plugin** come **Skript**

---

### Step 1️⃣: Preparare l'Audio

#### Opzione A: Audio già registrato (.ogg)
1. Registra il voiceover con qualunque app (OBS, Audacity, ecc.)
2. Esporta in formato **OGG** (Minecraft supporta solo .ogg)
3. Metti il file in: `/sounds/` della tua resource pack
   ```
   Minecraft/resourcepacks/MioResourcePack/assets/minecraft/sounds/voiceover/intro.ogg
   ```

4. Aggiungi a `sounds.json` del resource pack:
   ```json
   {
     "voiceover.intro": {
       "sounds": [
         {
           "name": "voiceover/intro",
           "stream": false
         }
       ],
       "subtitle": "Intro del Server"
     }
   }
   ```

**⚠️ IMPORTANTE:** Se il file è più lungo di 10 secondi, usa `"stream": true`

---

### Step 2️⃣: Creare la Struttura Cinematica

#### Layout base:
```
Crea uno "stage" dove la camera si muove.
Usa World Edit per costruire veloce:

//set stone (per il pavimento)
//walls (per i muri)
//sphere 30 dirt (per una collinetta)
```

**Posizionamenti importanti:**
```
Punto A (START): Dove inizia la camera
Punto B (END): Dove termina la camera
Punto PLAYER: Dove spawnare il giocatore (invisibile)
```

---

### Step 3️⃣: Comando Cinematica Base (Vanilla)

Se vuoi usare **SOLO vanilla** senza plugin:

```minecraft
# 1. Teleporta il player a posizione invisibile
/tp @s 100 100 100 0 0

# 2. Rendi il player invisibile
/effect give @s invisibility 1000 1 true

# 3. Avvia l'audio
/playsound voiceover:intro master @a 100 100 100 1 1

# 4. Muovi la camera (spectator mode mentale)
/execute as @s at @s run tp @s ^0 ^0 ^0.5 ~0.5 ~0
```

⚠️ **Questo è molto manuale.** Usiamo qualcosa di meglio:

---

### Step 4️⃣: Cinematica con Cinematic Camera (Migliorato)

**Opzione A: Usando `CinematicCam` Plugin**

Se installerai il plugin CinematicCam:

```yaml
# config.yml
cinematics:
  intro:
    duration: 20  # secondi
    path:
      start: "100 100 100 0 0"
      end: "150 120 110 45 -30"
    audio: "voiceover:intro"
    hidePlayer: true
```

Esecuzione:
```minecraft
/cinematic play intro
```

---

**Opzione B: Manuale con Datapacks**

Crea una funzione in `/datapacks/cinematic/data/cinematic/functions/`:

**intro.mcfunction:**
```minecraft
# Nascondi il giocatore
gamemode spectator @s
effect give @s invisibility 1000 1 true

# Posiziona all'inizio
tp @s 100 100 100 0 0

# Play audio
playsound voiceover:intro master @a 100 100 100 1 1

# Loop di movimento (ogni tick)
schedule function cinematic:intro_move 1t
```

**intro_move.mcfunction:**
```minecraft
# Muovi di poco ogni tick verso il punto finale
execute as @s at @s run tp @s ^0.2 ^0.1 ^0.5 ~1.5 ~0

# Se non hai raggiunto la fine (dopo ~20 secondi), ripeti
execute if score @s intro_timer < 400 intro_timer run:
  scoreboard players add @s intro_timer 1
  schedule function cinematic:intro_move 1t
```

---

### Step 5️⃣: Sincronizzazione Audio-Video

**Il trucco:** Avvia tutto nello STESSO momento

```minecraft
# Funzione principale "start_intro"
function cinematic:intro_start

# Dentro cinematic:intro_start:
gamemode spectator @s
tp @s 100 100 100 0 0
effect give @s invisibility 1000 1 true
playsound voiceover:intro master @a 100 100 100 1 1
schedule function cinematic:intro_move 1t replace
```

**Timing audio (FONDAMENTALE):**
- Se l'audio dura **20 secondi**, la camera deve muoversi per 20 secondi
- 1 secondo Minecraft = 20 tick
- Per 20 secondi: 20 × 20 = 400 tick

```minecraft
execute if score @s intro_timer matches 400 run:
  gamemode survival @s
  effect clear @s invisibility
  # Termina la cinematica
```

---

### ✅ TEST VELOCE:

```minecraft
# Usa questo comando per testare tutto:
/function cinematic:intro_start
```

Dovresti vedere:
1. ✓ Schermata nera (spectator)
2. ✓ Camera che si muove
3. ✓ Audio che parte
4. ✓ Dopo 20 sec: torna alla normalità

---

---

## PARTE 2: NPC INTERATTIVO CON TYPEWRITER

### Cosa ti servirà:
- **Citizens2** (per gli NPC)
- **Typewriter Plugin** (per i dialoghi stilizzati)
- **Interaction Handler** (per i click)

---

### Step 1️⃣: Installare i Plugin

```
1. Scarica Citizens2 dalla repo ufficiale:
   https://ci.citizensnpcs.co/job/Citizens2/
   
2. Scarica Typewriter:
   https://www.spigotmc.org/resources/typewriter.xxxxx/
   
3. Metti entrambi in /plugins/
4. Riavvia il server
```

---

### Step 2️⃣: Creare il tuo primo NPC

```minecraft
# Entra nel tuo server con OP

# Crea un NPC umano di nome "Guardiano"
/npc create Guardiano

# Dagli una skin (opzionale)
/npc skin set Guardiano steve

# Posizionalo dove vuoi
/npc teleport  # Ti porterà dall'NPC, lui rimarrà fermo
```

---

### Step 3️⃣: Configurare Typewriter per l'NPC

**File:** `/plugins/Typewriter/npcs/guardiano.yml`

```yaml
npc-id: 1  # ID dell'NPC (vedi con /npc info)

dialogue:
  greeting:
    text: "Ciao, viaggiatore!"
    delay: 50  # millisecondi tra ogni lettera
    
  main:
    text: |
      Benvenuto nella nostra città.
      Come posso aiutarti?
    delay: 40
    
  options:
    - text: "Dove sono?"
      response: "Sei nella Città Principale del nostro bellissimo server!"
      
    - text: "Chi sei?"
      response: "Sono il Guardiano. Proteggo questa città dalle minacce."
      
    - text: "[ESCI]"
      action: "close"

# Impostazioni stilistiche
style:
  color: "GOLD"
  sound: "ui.button.click"
  show-border: true
```

**⚠️ ATTENZIONE:** Sostituisci `1` con l'ID del tuo NPC!  
(Usa `/npc info` per vederlo)

---

### Step 4️⃣: Rendere l'NPC Interattivo

**Opzione A: Click Automatico (Consigliato)**

Usa uno script con **Skript**:

```yaml
# plugins/Skript/scripts/npc-dialogue.sk

on right click on entity:
    if entity is a Citizens NPC:
        name of entity is "Guardiano":
            send "[%entity%] Ciao! Clicca di nuovo per le opzioni."
            open dialogue of entity for player
```

---

**Opzione B: Command Trigger**

Aggiungi a `guardiano.yml`:

```yaml
triggers:
  on-click:
    command: "/typewriter dialogue %player% %npc_id% main"
```

Poi crea una Button/Interaction:

```minecraft
# Posiziona uno scudo con tripwire hook:
/give @s oak_button{display:{Name:'{"text":"Parla"}'}}

# O un blocco calpestabile:
/fill 100 100 100 102 100 102 weighted_pressure_plate
```

---

### Step 5️⃣: Dialogo Avanzato (Multi-scelta)

**File:** `/plugins/Typewriter/npcs/guardiano_advanced.yml`

```yaml
npc-id: 1

dialogue:
  start:
    text: "Scegli un argomento:"
    delay: 30
    options:
      - text: "💰 Lavoro"
        next: "job_dialogue"
      - text: "🗺️ Direzioni"
        next: "directions"
      - text: "❌ Arrivederci"
        action: "close"

  job_dialogue:
    text: "Cerchiamo minatori nel nostro villaggio!"
    delay: 35
    options:
      - text: "Mi interessa"
        action: "execute_command"
        command: "give %player% diamond 5"
        response: "Fantastico! Ecco una ricompensa iniziale."
      - text: "Indietro"
        next: "start"

  directions:
    text: |
      📍 Miniera: 500, 64, -300
      🏠 Home: 100, 64, 100
      ⛪ Tempio: -200, 70, 400
    delay: 25
    options:
      - text: "Indietro"
        next: "start"

# Suono durante il dialogo
sound: "block.note_block.bell"
```

---

### Step 6️⃣: Animazioni NPC

Rendi l'NPC più vivo durante il dialogo:

```yaml
animations:
  on_dialogue_start:
    - action: "animation"
      type: "wave"  # Saluta
    - action: "sound"
      sound: "entity.villager.celebrate"
      
  on_option_select:
    - action: "animation"
      type: "spin"  # Ruota
      duration: 10
```

---

### Step 7️⃣: NPC MOBILE

Crea un NPC che passeggia:

```minecraft
# Segna i waypoint dove vuoi che cammini
/npc path create intro_path

# Aggiungi punti al percorso (stando nei punti desiderati)
/npc path add

# Ripeti per 5-10 punti

# Abilita il movimento
/npc path set intro_path
/npc moveto intro_path
```

**File config:** `/plugins/Citizens/npcs.yml`

```yaml
npcs:
  1:
    name: Guardiano
    traits:
      waypoints:
        - list:
          - x: 100
            y: 64
            z: 100
          - x: 120
            y: 64
            z: 100
          - x: 120
            y: 64
            z: 80
        speed: 1.0  # Velocità movimento
        lookat: true  # Guarda i giocatori
```

---

### Step 8️⃣: Connettere Cinematica + NPC Typewriter

**Scenario:** L'intro cinematica termina, compare un NPC che parla.

```minecraft
# File: cinematic:intro_start (modificato)

gamemode spectator @s
tp @s 100 100 100 0 0
effect give @s invisibility 1000 1 true
playsound voiceover:intro master @a 100 100 100 1 1

# Dopo 20 secondi (400 tick), termina e fai parlare l'NPC
schedule function cinematic:intro_move 1t replace

# AGGIUNGI QUESTA RIGA (dopo che termina):
# (dentro intro_move, al tick 400)
execute if score @s intro_timer matches 400 run:
  gamemode survival @s
  effect clear @s invisibility
  
  # ✨ Attiva il dialogo NPC
  execute as @a[distance=..50] run typewriter dialogue @s 1 main
```

---

### ⚙️ CONFIGURATION.YML COMPLETA (Typewriter)

```yaml
typewriter:
  # Velocità di digitazione globale
  default-delay: 40
  
  # Colori disponibili
  colors:
    primary: "GOLD"
    secondary: "GRAY"
    accent: "LIGHT_PURPLE"
  
  # Suoni
  sounds:
    type: "ui.button.click"
    option: "item.armor.equip_diamond"
    close: "ui.button.click"
  
  # Bordo del dialogo
  border:
    enabled: true
    char: "═"
    top-bottom: "═"
    sides: "║"
  
  # Timeout dialogo (secondi)
  timeout: 120
```

---

---

## TROUBLESHOOTING

### ❌ "L'audio non si sente"
- ✓ Formato è .ogg?
- ✓ È in `sounds/` della resource pack?
- ✓ Hai aggiunto a `sounds.json`?
- ✓ Ricaricato la resource pack con F3+T?

### ❌ "L'NPC non compare"
```minecraft
/npc list  # Vedi se esiste?
/npc teleport  # Se esiste, teleportati da lui
/npc info  # Vedi ID e dettagli
```

### ❌ "Il dialogo non appare quando clicco"
- ✓ Plugin Typewriter è caricato? (`/plugins`)
- ✓ Il file YML è valido? (controlla sintassi YAML)
- ✓ L'ID dell'NPC nel file è corretto?

### ❌ "La camera si muove troppo veloce/lenta"
Modifica i tick in `intro_move.mcfunction`:

```minecraft
# Troppo veloce? Aumenta il delay
schedule function cinematic:intro_move 2t  # Aumentato da 1t

# Troppo lenta? Riduci
schedule function cinematic:intro_move 1t  # Standard
```

---

## 🎯 PROGETTO COMPLETO (TL;DR)

```
1. Registra voiceover → esporta in .ogg
2. Metti in resourcepack/sounds/
3. Crea struttura intro con World Edit
4. Fai la funzione con camera + audio
5. Crea NPC con Citizens (/npc create)
6. Configura Typewriter YAML
7. Aggiungi dialogo multi-scelta
8. Rendi mobile il percorso
9. Connetti fine cinematica → inizio dialogo

✅ FATTO!
```

---

## 📚 LINK UTILI

- **Citizens2**: https://wiki.citizensnpcs.co/
- **Typewriter Docs**: https://www.spigotmc.org/resources/
- **World Edit**: https://worldedit.enginehub.org/
- **Spigot MC Docs**: https://hub.spigotmc.org/javadocs/

---

## 💡 CONSIGLI PRO

1. **Sincronizzazione audio:** Usa sempre lo stesso tick per audio + movimento
2. **Qualità audio:** Componi l'audio a 44.1kHz, mono, .ogg
3. **Test frequent:** Testare ogni 5 minuti è meglio che alla fine
4. **Performance:** Non avere 100 NPC che parlano insieme
5. **Backup:** Salva sempre config YAML prima di editare

---

**Fatto con ❤️ per giocatori Minecraft 1.21.11**
