/* 
Nokia Tune
Connectez un buzzer piézo ou un haut-parleur à la broche 11 ou sélectionnez une nouvelle broche.
Plus de chansons disponibles sur https://github.com/robsoncouto/arduino-songs
 
Robson Couture, 2019
*/
# définir  NOTE_B0  31
# définir  NOTE_C1  33
# définir  NOTE_CS1  35
# définir  NOTE_D1  37
# définir  NOTE_DS1  39
# définir  NOTE_E1  41
# définir  NOTE_F1  44
# définir  NOTE_FS1  46
# définir  NOTE_G1  49
# définir  NOTE_GS1  52
# définir  NOTE_A1  55
# définir  NOTE_AS1  58
# définir  NOTE_B1  62
# définir  NOTE_C2  65
# définir  NOTE_CS2  69
# définir  NOTE_D2  73
# définir  NOTE_DS2  78
# définir  NOTE_E2  82
# définir  NOTE_F2  87
# définir  NOTE_FS2  93
# définir  NOTE_G2  98
# définir  NOTE_GS2  104
# définir  NOTE_A2  110
# définir  NOTE_AS2  117
# définir  NOTE_B2  123
# définir  NOTE_C3  131
# définir  NOTE_CS3  139
# définir  NOTE_D3  147
# définir  NOTE_DS3  156
# définir  NOTE_E3  165
# définir  NOTE_F3  175
# définir  NOTE_FS3  185
# définir  NOTE_G3  196
# définir  NOTE_GS3  208
# définir  NOTE_A3  220
# définir  NOTE_AS3  233
# définir  NOTE_B3  247
# définir  NOTE_C4  262
# définir  NOTE_CS4  277
# définir  NOTE_D4  294
# définir  NOTE_DS4  311
# définir  NOTE_E4  330
# définir  NOTE_F4  349
# définir  NOTE_FS4  370
# définir  NOTE_G4  392
# définir  NOTE_GS4  415
# définir  NOTE_A4  440
# définir  NOTE_AS4  466
# définir  NOTE_B4  494
# définir  NOTE_C5  523
# définir  NOTE_CS5  554
# définir  NOTE_D5  587
# définir  NOTE_DS5  622
# définir  NOTE_E5  659
# définir  NOTE_F5  698
# définir  NOTE_FS5  740
# définir  NOTE_G5  784
# définir  NOTE_GS5  831
# définir  NOTE_A5  880
# définir  NOTE_AS5  932
# définir  NOTE_B5  988
# définir  NOTE_C6  1047
# définir  NOTE_CS6  1109
# définir  NOTE_D6  1175
# définir  NOTE_DS6  1245
# définir  NOTE_E6  1319
# définir  NOTE_F6  1397
# définir  NOTE_FS6  1480
# définir  NOTE_G6  1568
# définir  NOTE_GS6  1661
# définir  NOTE_A6  1760
# définir  NOTE_AS6  1865
# définir  NOTE_B6  1976
# définir  NOTE_C7  2093
# définir  NOTE_CS7  2217
# définir  NOTE_D7  2349
# définir  NOTE_DS7  2489
# définir  NOTE_E7  2637
# définir  NOTE_F7  2794
# définir  NOTE_FS7  2960
# définir  NOTE_G7  3136
# définir  NOTE_GS7  3322
# définir  NOTE_A7  3520
# définir  NOTE_AS7  3729
# définir  NOTE_B7  3951
# définir  NOTE_C8  4186
# définir  NOTE_CS8  4435
# définir  NOTE_D8  4699
# définir  NOTE_DS8  4978
# définir  REST  0
 
 
// changez ceci pour rendre la chanson plus lente ou plus rapide
int tempo = 180 ;
 
// changez ceci en n'importe quelle broche que vous voulez utiliser
entier buzzer = 11 ;
 
// notes de la moledy suivies de la durée.
// un 4 signifie une noire, 8 une dix-huitième, 16 une double-croche, ainsi de suite
// !!les nombres négatifs sont utilisés pour représenter les notes pointées,
// donc -4 signifie une noire pointée, c'est-à-dire une noire plus une dix-huitième !!
int mélodie[] = {
 
 // Sonnerie Nokia
 // Partition disponible sur https://musescore.com/user/29944637/scores/5266155
 
NOTE_E5, 8 , NOTE_D5, 8 , NOTE_FS4, 4 , NOTE_GS4, 4 ,
NOTE_CS5, 8 , NOTE_B4, 8 , NOTE_D4, 4 , NOTE_E4, 4 ,
NOTE_B4, 8 , NOTE_A4, 8 , NOTE_CS4, 4 , NOTE_E4, 4 ,
REMARQUE_A4, 2 ,
} ;
 
// sizeof donne le nombre d'octets, chaque valeur int est composée de deux octets (16 bits)
// il y a deux valeurs par note (hauteur et durée), donc pour chaque note il y a quatre octets
int notes = sizeof (mélodie) / sizeof (mélodie[ 0 ]) / 2 ;
 
// ceci calcule la durée d'une ronde en ms
int note entière = ( 60000 * 4 ) / tempo ;
 
int diviseur = 0 , noteDuration = 0 ;
 
annuler  la configuration () {
 // itération sur les notes de la mélodie.
 // Rappelez-vous, le tableau est le double du nombre de notes (notes + durées)
 for ( int thisNote = 0 ; thisNote < notes * 2 ; thisNote = thisNote + 2 ) {
 
 // calcule la durée de chaque note
diviseur = mélodie[thisNote + 1 ];
 si (diviseur > 0 ) {
 // note normale, continuez
noteDuration = (note entière) / diviseur ;
} sinon  si (diviseur < 0 ) {
 // les notes pointées sont représentées avec des durées négatives !!
noteDuration = (note entière) / abs (diviseur);
noteDuration *= 1.5 ;// augmente la durée de moitié pour les notes pointées
}
 
 // nous ne jouons la note que pendant 90 % de la durée, laissant 10 % comme pause
 tonalité (buzzer, mélodie[thisNote], noteDuration * 0.9 );
 
 // Attendre la durée spécifiée avant de jouer la note suivante.
 retard (noteDuration);
 
 // arrête la génération de la forme d'onde avant la note suivante.
 pas une (buzzer);
}
}
 
 boucle vide () {
 // pas besoin de répéter la mélodie.
}