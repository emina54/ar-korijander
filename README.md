# AR Korijander

Edukativna Android aplikacija proširene stvarnosti (AR) o biljci korijander, izrađena kao samostalni projekat iz predmeta **Računarska grafika** na Elektrotehničkom fakultetu Univerziteta u Sarajevu.

## Kako radi

Kada korisnik usmjeri kameru mobitela prema fotografiji korijandera (`imagerec.png`), aplikacija je prepoznaje i na stvarnoj površini prikazuje realističan 3D model biljke. Korisnik se može kretati oko modela i razgledati ga iz svih uglova.

Oko modela se nalaze tri interaktivna objekta:

- **Čajna šolja** – video o pripremi čaja od korijandera
- **Bočica eteričnog ulja** – tekst o upotrebi korijandera u aromaterapiji
- **Pizza** – slika i opis korijandera kao začina u svjetskoj kuhinji

## Tehnologije

- **Unity** – razvoj AR aplikacije za Android
- **Blender** – modeliranje i teksturiranje 3D modela korijandera
- Prepoznavanje slike (image tracking)

## Sadržaj repozitorija

- `Model/` – 3D model korijandera (`.blend` i `.fbx`) i teksture
- `Renderi/` – renderi modela
- `imagerec.png` – slika marker za prepoznavanje
- `VIDEO.mp4` – demonstracija aplikacije

## Instalacija

Instalacijski fajl za Android (`.apk`) nalazi se u dijelu [Releases](../../releases).

1. Preuzeti `.apk` na Android mobitel.
2. Dozvoliti instalaciju iz nepoznatih izvora i instalirati aplikaciju.
3. Pokrenuti aplikaciju i usmjeriti kameru prema slici `imagerec.png` (na ekranu ili isprintanoj).

## Autorica

Emina Hadžić
