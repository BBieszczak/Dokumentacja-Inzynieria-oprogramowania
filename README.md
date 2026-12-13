# Dokumentacja — Inżynieria oprogramowania

Projekt dokumentacji dla **Systemu Benchmarku Szeregów Czasowych** (praca inżynierska: *„Modele Foundation vs Klasyka: Benchmark Szeregów Czasowych”*).

## Struktura katalogów

```text
├── docs/
│   ├── 01-opis-systemu/    # Spotkanie 1: karta systemu, interesariusze, funkcjonalności, RFI, RFP
│   ├── 02-wymagania/       # Spotkanie 2: wymagania FR/NFR, scenariusze, diagram przypadków użycia (.puml + .png)
│   ├── 03-projekt/         # Spotkania 3 i 4: klasy, pakiety, komponenty i sekwencje (.tex + .puml + .png)
│   ├── 04-testy/           # Miejsce na dokumentację testów (kolejne spotkania)
│   └── zalaczniki/         # Dodatkowe załączniki
├── szablon/                # Strona tytułowa, wstęp, zakończenie, literatura i logo uczelni
├── src/                    # Miejsce na kod źródłowy systemu
├── praca.tex               # Główny plik LaTeX łączący rozdziały
├── praca.pdf               # Skompilowany dokument PDF
├── szablon.cls             # Klasa dokumentu LaTeX (UR)
└── polski.sty              # Obsługa języka polskiego w LaTeX
```

## Kompilacja PDF

```bash
pdflatex praca.tex
pdflatex praca.tex
```
