# Traduire un fichier .book en MIDI

[Version anglaise](book-midi-translation.md)

Un fichier `.book` décrit un carton de musique. Ce lecteur parle MIDI. Il est également capable de lire ces fichiers et d’en proposer une traduction dynamique vers MIDI, en utilisant la configuration présentée dans cet article. Le fichier YAML est la petite table qui dit quelle piste du carton devient quelle note MIDI.

On écrit un fichier YAML par gamme d’instrument. Tous les cartons perforés pour cette gamme peuvent le partager.

## Ce que contient un fichier .book

`.book` est le format de carton virtuel de [Barrel Organ Discovery](https://www.barrel-organ-discovery.org/) et d’[APrint](https://github.com/barrelorgandiscovery/aprintproject). C’est du XML en clair. On peut l’ouvrir dans un éditeur de texte. La structure est décrite dans [Carton virtuel](https://barrelorgandiscovery.github.io/APrintDoc/product/CartonVirtuel/). L’espace de noms XML est `http://barrelorgandiscovery.org/virtualbook/2016`.

Deux parties comptent pour la lecture :

- La **gamme** (`gamme`) nomme l’instrument et liste ses pistes : notes de mélodie, percussions et commandes de registre. Les fichiers de gamme publics sont listés sur [Gammes](https://www.barrel-organ-discovery.org/instruments/gamma/).
- Les **trous** sont les perforations. Chaque trou a un numéro de piste, un instant de début et une durée. Ce lecteur lit ces temps en microsecondes, la même unité que la [console de scripts d’APrint](https://barrelorgandiscovery.github.io/APrintDoc/product/scripting/scripting_first_steps_quickscripts/).

Un court extrait ressemble à ceci :

```xml
<ns:scale name="27 notes"
    xmlns:ns="http://barrelorgandiscovery.org/virtualbook/2016">
  <ns:definition>
    <ns:tracks>
      <ns:track xsi:type="ns:TrackNoteDef"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
        <ns:no>0</ns:no>
        <ns:note>G3</ns:note>
      </ns:track>
    </ns:tracks>
  </ns:definition>
</ns:scale>
<ns:holes>
  <ns:hole timestamp="900000" length="200000" track="0"/>
</ns:holes>
```

La piste `0` est une touche sol3. Le trou commence à 0,9 s et reste ouvert pendant 0,2 s. Le lecteur enverra un note-on au début et un note-off à la fin, à la vélocité maximale (127).

Le nom de la gamme est l’attribut `name`. Ici, c’est `27 notes`. Ce nom choisit le fichier YAML.

## Où placer le fichier YAML

Nommez le fichier d’après la gamme, et ajoutez `.yml` :

```text
27 notes.yml
```

Placez ce fichier dans le dossier depuis lequel vous lancez le programme. Le lecteur le cherche là, en utilisant le nom de gamme enregistré dans le carton. Un carton nommé `waltz.book` avec la gamme `27 notes` utilise toujours `27 notes.yml`.

Les espaces et les majuscules doivent correspondre au nom de la gamme. `52 Limonaire` a besoin d’un fichier nommé `52 Limonaire.yml`. Un exemple complet pour cette gamme se trouve dans le dépôt sous [`sample 52 Limonaire.yml`](../sample%2052%20Limonaire.yml). Copiez-le et retirez le préfixe `sample ` pour que le lecteur puisse le trouver.

Quand le fichier est absent, le lecteur construit une table par défaut à partir de la gamme. Cette table par défaut est décrite à la fin.

## Le plus petit fichier utile

```yaml
name: 27 notes
mapping:
  0:
    midi_channel: 0
    note: 55
  1:
    midi_channel: 0
    note: 59
```

Lisez-le ainsi :

| Ligne | Signification |
| --- | --- |
| `name` | Un titre pour cette traduction. N’importe quel texte court convient. |
| `mapping` | La table des pistes. |
| `0:` et `1:` | Numéros de piste du carton. Ce sont les valeurs `<ns:no>`, les mêmes numéros que `track` sur un trou. |
| `midi_channel` | Canal MIDI, compté à partir de 0. `0` est le premier canal. |
| `note` | Numéro de note MIDI de 0 à 127. `60` est le do central (C4). `69` est le la4 (A4). |

Une piste que vous omettez dans `mapping` reste muette. C’est ainsi que l’on écarte une touche que l’instrument MIDI ne peut pas jouer.

Indentez avec des espaces, comme dans l’exemple. Le numéro de piste est un nombre nu, et `note` est aussi un nombre. Le fichier n’accepte pas de noms tels que `C4` dans le champ `note`.

Numéros de notes utiles :

| Hauteur écrite | Numéro MIDI |
| --- | --- |
| C3 | 48 |
| G3 | 55 |
| C4 | 60 |
| A4 | 69 |
| C5 | 72 |

Sur un module sonore General MIDI, le canal `9` est le kit de batterie (souvent affiché comme canal 10 lorsque l’écran compte à partir de 1). La mélodie reste sur `0` à `8` ou `10` à `15`.

## Mélodie, percussions et registres

Concevez la table par rôle. La gamme classe déjà les pistes. Dans le XML du carton, `xsi:type` indique le rôle d’une piste :

- `ns:TrackNoteDef` est un tuyau ou une anche. Son `<ns:note>` est la hauteur, écrite `C`, `C#`, `D`, et ainsi de suite, plus une octave. Recopiez cette hauteur en numéro MIDI.
- `ns:TrackDrum` est une percussion. Le carton enregistre un code de percussion et, sur certains instruments, un décalage, parce que le coup peut tomber à la fin du trou. Placez cette piste sur le canal `9` et choisissez vous-même la note de batterie. Des choix General MIDI courants sont `36` pour une grosse caisse et `38` pour une caisse claire.
- `ns:TrackRegisterControlStartDef` et `ns:TrackRegisterControlResetDef` sont des commandes de registre : un jeu, un trémolo, une expression. Donnez à la piste une note que votre instrument MIDI utilise pour cette commande. La note reste tenue tant que le trou est ouvert.

```yaml
name: 27 notes
mapping:
  # chant, piste 0, écrite G3 dans la gamme
  0:
    midi_channel: 0
    note: 55
  # grosse caisse
  24:
    midi_channel: 9
    note: 36
  # un registre, tenu pendant que son trou passe devant le lecteur
  26:
    midi_channel: 0
    note: 24
```

Les commentaires commençant par `#` sont autorisés. Le lecteur les ignore.

Deux champs supplémentaires peuvent apparaître dans un fichier, comme dans l’exemple Limonaire :

```yaml
global_parameters:
  read_size: 2.0
mapping:
  0:
    midi_channel: 0
    note: 55
    modifier: MECHANICAL_READ
```

`read_size` est facultatif. `modifier` est facultatif et vaut soit `MECHANICAL_READ`, soit `PERCUSSION_TRIGGERED_AT_END`. La lecture tient la note choisie du début du trou jusqu’à la fin du trou dans les deux cas. Pour changer ce que vous entendez, changez `midi_channel` et `note`.

## Quand il n’y a pas de fichier YAML

Le lecteur construit alors une table à partir de la définition de la gamme :

- Chaque piste de note va sur le canal `0`. Le numéro MIDI est la hauteur écrite, une octave plus bas. Une note de gamme `C4` (numéro 60) est envoyée comme `48`.
- Chaque piste de percussion va sur le canal `9`, note `45`.
- Les pistes de registre restent muettes.

Écrivez un fichier YAML lorsque cette table par défaut n’est pas l’instrument que vous voulez piloter : une autre octave, une vraie note de batterie, des percussions sur leur propre canal, ou un registre qui doit envoyer une note de commande.

## Références

- [Barrel Organ Discovery](https://www.barrel-organ-discovery.org/), le projet à l’origine du carton virtuel.
- [Carton virtuel, le format .book](https://barrelorgandiscovery.github.io/APrintDoc/product/CartonVirtuel/).
- [Gammes](https://www.barrel-organ-discovery.org/instruments/gamma/), les fichiers de gamme partagés.
- [APrint](https://github.com/barrelorgandiscovery/aprintproject), le programme qui lit et écrit les fichiers `.book`.
- [Scripts APrint : trous, pistes et microsecondes](https://barrelorgandiscovery.github.io/APrintDoc/product/scripting/scripting_first_steps_quickscripts/).
