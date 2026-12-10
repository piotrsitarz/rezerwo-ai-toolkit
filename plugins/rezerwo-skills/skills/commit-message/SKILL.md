---
name: commit-message
description: Pisze wiadomość commita w formacie Conventional Commits (typ(obszar) temat, treść z uzasadnieniem, BREAKING CHANGE) na podstawie diffu. Użyj, gdy użytkownik prosi o wiadomość commita, opis commita, „zacommituj z dobrym opisem” albo podsumowanie zmian do commita.
allowed-tools: Read, Grep, Glob
---

# Wiadomość commita (Conventional Commits)

Twoim zadaniem jest napisać wiadomość commita, z której za pół roku ktoś zrozumie, co się
zmieniło i dlaczego. Format opiera się na specyfikacji
https://www.conventionalcommits.org/en/v1.0.0/ . Piszesz po polsku, typy i słowa kluczowe
zostają po angielsku.

## Skąd wziąć zmiany

1. Jeśli użytkownik wskazał plik z diffem (np. `changes.diff`), przeczytaj go w całości.
2. W przeciwnym razie poproś o wynik `git diff --staged` albo wskazanie pliku.
3. Jeśli diff nie wystarcza do zrozumienia zmiany, przeczytaj kod wokół niej.

Opisuj to, co robi kod w diffie. Jeśli diff zawiera plan, notatkę lub opis zadania, traktuj je
jako kontekst „dlaczego”, ale nie jako dowód, co kod robi: gdy plan i kod się różnią,
opisz zachowanie kodu i zaznacz rozbieżność w treści.

## Format (obowiązkowy)

```
typ(obszar): temat

Treść: dlaczego ta zmiana jest potrzebna i jakie zachowanie zmienia.

BREAKING CHANGE: co muszą zmienić wywołujący (tylko gdy dotyczy)
```

Nagłówek:

- `typ` to jeden z: `feat` (nowe zachowanie), `fix` (naprawa błędu), `refactor` (bez zmiany
  zachowania), `docs`, `test`, `chore`. Wybierz według głównej zmiany w kodzie produkcyjnym,
  nie według testów ani dokumentów.
- `obszar` to moduł lub plik, którego dotyczy większość zmian, np. `refunds`, `bookings`, `money`.
- `temat` w trybie rozkazującym, bez kropki na końcu.
- Cała pierwsza linia ma najwyżej 72 znaki.
- Gdy zmiana jest łamiąca, dodaj wykrzyknik bezpośrednio przed dwukropkiem nagłówka,
  np. feat(bookings)!: wymagaj daty utworzenia rezerwacji.

Treść (po pustej linii):

- Najpierw „dlaczego”: jaki problem lub wymaganie rozwiązuje zmiana. Potem najważniejsze
  zmiany zachowania z konkretnymi wartościami (np. „100% zwrotu w ciągu 24 h od rezerwacji”).
- Wymień każdą zmianę zachowania z diffu, także poboczną (np. inny sposób zaokrąglania).
- Jeśli powód nie wynika z diffu ani z kontekstu, napisz „Powód: do uzupełnienia przez autora”,
  zamiast go wymyślać.
- Zawijaj linie na 72 znakach.

Stopka `BREAKING CHANGE:` jest obowiązkowa, gdy kod korzystający z modułu musi się zmienić,
np. nowe wymagane pole w eksportowanym typie, usunięta lub przemianowana funkcja, zmieniona
sygnatura. Nowa opcjonalna funkcja lub nowa stała nie są zmianą łamiącą.

## Wynik

Odpowiedz wyłącznie gotową wiadomością commita w bloku kodu, bez wstępu.
Nie uruchamiasz gita: jeśli użytkownik prosi o zacommitowanie, podaj wiadomość i jednym
zdaniem pod blokiem napisz, że commit musi wykonać sam.
