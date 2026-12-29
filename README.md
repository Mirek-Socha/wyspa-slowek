# Wyspa słówek

Darmowa aplikacja na Androida do nauki angielskich słówek dla dzieci w wieku około 7–10 lat. Rodzic przygotowuje słowa, dziecko ćwiczy je w krótkich porcjach i zapełnia nimi wyspy.

![Jak to działa](docs/schemat.png)

## Co widzi dziecko

| Mapa wysp | Wyspa z poznanymi słowami |
| --- | --- |
| ![Mapa](docs/mapa.png) | ![Wyspa](docs/wyspa.png) |

| Wybór słowa | Układanie z liter |
| --- | --- |
| ![Wybór](docs/cwiczenie-wybor.png) | ![Litery](docs/cwiczenie-litery.png) |

| Pisanie z zaznaczonym błędem | Brakujące słowo w zdaniu |
| --- | --- |
| ![Pisanie](docs/cwiczenie-pisanie.png) | ![Zdanie](docs/cwiczenie-zdanie.png) |

## Możliwości

- **Dwa poziomy.** *Lis* (młodsze dziecko): słuchanie, układanie z liter, polecenia czytane na głos. *Sowa* (starsze): pisanie, dyktando, zdania z luką.
- **Powtórki rozłożone w czasie:** po 1, 2, 4, 7, 14 i 30 dniach.
- **Wymowa** brytyjska lub amerykańska, nagrywanie i porównywanie własnego głosu.
- **Tryb przed sprawdzianem:** wybór wysp i terminu, test na start, porcje po 5 słów, próbny sprawdzian.
- **Własne słówka:** wpisane w aplikacji, z Arkusza Google lub pliku CSV; wymiana zestawów kodem QR.
- **Obrazki** dobierane automatycznie, z możliwością zmiany.
- **Statystyki dla rodzica:** czas pracy, odpowiedzi, trudne słowa, zapis do CSV.
- Motyw jasny, ciemny lub automatyczny; obsługa klawiatury fizycznej.

## Jak zacząć

1. Pobierz `wyspa-slowek.apk` z sekcji **Releases** i zainstaluj (Android 10 lub nowszy). Zezwól jednorazowo na instalację z tego źródła.
2. Wybierz poziom: *Lis* albo *Sowa*. Sprawdź, czy słychać angielskie słowo.
3. Wejdź w **Dla rodzica** i ustal czterocyfrowy PIN.
4. Dodaj słówka albo zostaw gotowe.
5. Dziecko dotyka **Ćwicz dzisiaj**. Wystarczy raz dziennie.

## Dla rodzica

| Panel rodzica | Statystyki (dane przykładowe) |
| --- | --- |
| ![Panel](docs/rodzic.png) | ![Statystyki](docs/statystyki.png) |

### Słówka z Arkusza Google

Wzór: [`tools/wzor-slowek.xlsx`](tools/wzor-slowek.xlsx). Przykład:

| wyspa | polski | angielski | zdanie | obrazek | dla kogo |
| --- | --- | --- | --- | --- | --- |
| Kuchnia | łyżka | spoon | I eat with a spoon. | 🥄 | |
| Kuchnia | lodówka | fridge | The milk is in the fridge. | | Sowa |
| Rodzina | mama | mum / mom | My mum is nice. | | |

1. Udostępnij arkusz: *Każda osoba mająca link* (przeglądający). Nie wpisuj w nim imion ani innych danych osobowych.
2. W aplikacji: **Dla rodzica → Słówka z arkusza**, wklej link i dotknij **Połącz**.
3. Po zmianach dotknij **Pobierz zmiany teraz**.

### Przed sprawdzianem

![Przed sprawdzianem](docs/sprawdzian.png)

Przycisk **Przed sprawdzianem** na mapie: zaznacz wyspy, wskaż termin, a aplikacja zacznie od słów, których dziecko jeszcze nie umie.

## Prywatność

- Postępy i rejestr zostają na urządzeniu.
- Internet służy tylko do pobrania arkusza na żądanie rodzica.
- Aparat jest używany do kodów QR, mikrofon do nagrywania głosu.
- Kopia zapasowa (w panelu rodzica) obejmuje postępy i zestawy, bez rejestru i nagrań.

[Opis zmian](CHANGELOG.md) · [Licencje składników](LICENCJE.md)
