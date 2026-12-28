# friendly-sevcik-inventor
hello
- [ table composer (Mozart) ]  HBATM [ table du nom exact de la pieceè (belongs to nom de la piece simple : serenade, trio ou concerto) ]
- table composer HABTN [Rythm name comme noire pointée  ou intervalle (meme corde ou corde differente), ou technique d'artchet comme stacato ou rythme ecourte] qui HABTM one or several [table bowing style]
- sur la même page on voit : point de contact
- ------
- vitesse
- ----
- pression
- -----
- timbre (enregistrement)


bach
-

- rythmt triolet (rythme)
- oH M uH
- upbow \downbow upbow (bowing style)
- ------
- vitesse
- ----
- pression
- -----
- timbre (enregistrement)

Tables
-


- Composer
- id, nom, époque, dates
- 
- PieceType
- id, nom simple, sérénade, trio, concerto, symphonie, scherzo
- 
- Piece
- id, nom exact, année, belongs to Composer, belongs to PieceType
- 
- ScoreEdition
- id, belongs to Piece, type urtext / édition pratique / partie orchestre, éditeur, qui a ajouté doigtés, coups d'archet, nuances
- 
- Instrument
- id, nom, famille
- 
- Passage
- id, belongs to Piece, mesures, mètre, changements de mètre, tempo écrit, character markings
- HABTM Instrument, avec rôle mélodie / accompagnement / doublure, nuance écrite par instrument
- 
- Pattern
- id, belongs to Passage, type rythme / intervalle / technique
- nom, triolet, noire pointée, grand saut même corde / corde différente, altération, rythme écourté
- 
- BowingStyle
- id, nom, sautillé, spiccato, détaché, legato, staccato, upbow-downbow-upbow
- 
- PatternBowing
- Pattern HABTM BowingStyle
- 
- Nuance
- id, nom pp p mf f crescendo subito, belongs to Passage, belongs to Instrument
- 
- TriangleSetting
- id, contact pres ou loin du chevalet, contact OH/M/UH, vitesse archet, pression, timbre attendu
- Nuance HABTM TriangleSetting, selon pièce et rôle
- 
- BowDistribution
- id, zone talon/milieu/pointe/balance point, quantité par note, groupe
- belongs to Pattern, belongs to BowingStyle
- tempo min, tempo norm, tempo max, partage valable seulement à ce tempo
- 
- Video
- id, lien YouTube, orchestre, chef, année, belongs to Passage
- usage: démo step 1 / preuve norm step 2
- tempo mesuré, caractère entendu, triangle entendu far
- 
- Recording
- id, qui moi/pro, field near/far, distance, belongs to TriangleSetting, belongs to Pattern
- timbre entendu, audible oui/non, articulé oui/non
- 
- Annotation, table centrale
- id, belongs to Piece, belongs to Passage
- élément type: coup d'archet, tempo, mètre, altération, character, nuance, triangle, far/near, intervalle, autres instruments, édition, partage
- catégorie: 1 Bowing, 2 Where it goes wrong, 3 Style
- précision: bon / mauvais
- niveau: Obéir qualifie, Norm crédible, Individualité mesurée choisit, Hors norm élimine
- source type: urtext, édition, article, contexte, vidéo démo, vidéos norm, enregistrement moi
- preuve: combien vidéos 7/10, lien, mesure, enregistrement near/far
- texte libre
- 
- Page d'un morceau
- 
- Piece, édition urtext, passage, autres instruments et rôles, patterns, annotations triées 1/2/3, bon/mauvais, niveau step, triangle, bow distribution à tempo, vidéos norm, mes enregistrements near/far.

