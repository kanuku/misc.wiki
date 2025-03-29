
# Basis Terminal Commando's voor macOS

## Huidige locatie tonen / Waar ben je?

```bash
# print work directory
pwd
```

## Inhoud van een map tonen

```bash
# list directory
ls
```

## Inhoud met details tonen

```bash
# list with details
ls -l
```

## Verborgen bestanden tonen

```bash
# list all, including hidden files
ls -a
```

## Bestanden en mappen in leesbare vorm tonen

```bash
# human-readable sizes
ls -lh
```

## Naar een map gaan

```bash
# change directory
cd mapnaam
```

## Terug naar de vorige map

```bash
cd -
```

## Naar de root-map gaan

```bash
cd /
```

## Naar je home-directory gaan

```bash
cd ~
```

## Naar de bovenliggende map gaan

```bash
cd ..
```

## Mapstructuur als boom tonen (vereist 'tree')

```bash
tree
```

## Nieuwe map maken

```bash
mkdir mapnaam
```

## Nieuw bestand maken

```bash
touch bestandsnaam.txt
```

## Bestand verwijderen

```bash
rm bestandsnaam.txt
```

## Map verwijderen

```bash
rm -r mapnaam
```

## Bestand of map hernoemen/verplaatsen

```bash
mv oude_naam nieuwe_naam
```

## Bestand kopiëren

```bash
cp bestand.txt doelmap/
```

## Map kopiëren

```bash
cp -r mapnaam doelmap/
```

## Zoeken naar bestanden op naam

```bash
find . -name "naam*"
```

## Zoeken naar tekst in bestanden

```bash
grep "zoekwoord" bestandsnaam
```

## Zoeken naar tekst in alle bestanden binnen een map

```bash
grep -r "zoekwoord" .
```
