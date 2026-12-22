# Stopka Gmail z grafiką na GitHubie

Dec 22, 2026 · @Damian

Na GitHub trafia tylko grafika stopki (baner lub logo). Plik HTML z danymi kontaktowymi zostaje na Twoim komputerze, a do Gmaila wklejasz stopkę skopiowaną z przeglądarki.

## 1. Przygotuj grafikę

1. Zapisz ją jako PNG lub JPG. SVG nie wyświetla się w Gmailu.
2. Przygotuj plik co najmniej dwa razy szerszy niż rozmiar w stopce, np. 1200 px dla banera 600 px.
3. Nadaj nazwę bez spacji i polskich znaków, np. `Damian-Wilk-stopka.png`.
4. Wybierz jasne tło zamiast przezroczystego, żeby ciemne elementy były widoczne w ciemnym motywie.

## 2. Utwórz repozytorium

Masz już repozytorium? Pomiń ten krok i przejdź do kroku 3.

1. Zaloguj się na [github.com](https://github.com).
2. W prawym górnym rogu kliknij **+**, a potem **New repository**.
3. W polu **Repository name** wpisz `stopka`.
4. Ustaw widoczność **Public**. Przy prywatnym repozytorium odbiorcy nie zobaczą grafiki.
5. Włącz dodanie pliku **README**.
6. Kliknij **Create repository**.

Wszystko w tym repozytorium jest publiczne. Nie wgrywaj tam pliku HTML z telefonem i e-mailem.

## 3. Albo użyj istniejącego repozytorium

Repozytorium AdWolves na stopki już istnieje: [github.com/AdWolves/stopka](https://github.com/AdWolves/stopka).

1. Zaloguj się na GitHubie na konto **AdWolves** albo na konto, które ma prawo zapisu w tym repozytorium.
2. Otwórz [github.com/AdWolves/stopka](https://github.com/AdWolves/stopka).
3. Sprawdź, czy obok nazwy widać **Public**, a nad listą plików gałąź **main**.
4. Sprawdź na liście, czy nie ma już pliku o tej samej nazwie. Wgranie takiego pliku zastąpi obecny, więc nowej grafice nadaj inną nazwę, np. `Imie-Nazwisko-stopka.png`.

Jeśli nie widzisz przycisku **Add file**, nie masz prawa zapisu. Poproś właściciela konta AdWolves o dostęp.

## 4. Wgraj grafikę

1. W repozytorium kliknij **Add file**, a potem **Upload files**.
2. Przeciągnij plik PNG lub JPG do okna.
3. Kliknij **Commit changes** i poczekaj, aż plik pojawi się na liście.

## 5. Skopiuj bezpośredni link

1. Kliknij nazwę grafiki na liście plików.
2. Otwórz menu **⋯** w prawym górnym rogu podglądu i wybierz **Copy permalink**.
3. Wklej link w pasek adresu przeglądarki, dopisz na końcu `?raw=true` i naciśnij Enter.
4. Skopiuj nowy adres z paska. Tego adresu użyjesz w stopce.

Poprawny adres wygląda tak:

```
https://raw.githubusercontent.com/LOGIN/stopka/CIAG-ZNAKOW/Damian-Wilk-stopka.png
```

Otwórz go w oknie incognito. Powinna pojawić się sama grafika, bez strony GitHuba i bez logowania.

## 6. Wstaw link do pliku HTML

1. Kliknij plik stopki prawym przyciskiem i otwórz go w Notatniku. Jeśli go nie masz, wklej poniższy kod do nowego pliku i zapisz jako `stopka.html` z kodowaniem UTF-8.
2. Podmień link do grafiki i dane kontaktowe.
3. Ustaw szerokość: zmień `600` we wszystkich trzech miejscach. Wysokość dopasuje się sama.
4. Zapisz plik.

```html
<!DOCTYPE html>
<html lang="pl">
<head><meta charset="utf-8"><title>Stopka</title></head>
<body>
<table cellpadding="0" cellspacing="0" border="0" style="width:100%; max-width:600px; font-family:Arial, sans-serif; font-size:14px; line-height:20px; color:#333333;">
<tr><td style="padding:0 0 12px 0;">
<a href="https://TWOJA-STRONA.pl" target="_blank"><img src="LINK-Z-GITHUBA" alt="Imię Nazwisko, Stanowisko" width="600" border="0" style="width:100%; max-width:600px; height:auto; display:block;"></a>
</td></tr>
<tr><td>
<strong>t.</strong> <a href="tel:+48000000000" style="color:#333333; text-decoration:none;">+48 000 000 000</a><br>
<strong>e.</strong> <a href="mailto:ADRES@TWOJA-STRONA.pl" style="color:#333333; text-decoration:none;">ADRES@TWOJA-STRONA.pl</a><br>
<strong>w.</strong> <a href="https://TWOJA-STRONA.pl" style="color:#333333; text-decoration:none;">TWOJA-STRONA.pl</a>
</td></tr>
</table>
</body>
</html>
```

## 7. Wklej stopkę do Gmaila

1. Otwórz plik HTML w przeglądarce (dwuklik).
2. Zaznacz wszystko i skopiuj: Ctrl+A, potem Ctrl+C. Na Macu użyj Cmd.
3. W Gmailu na komputerze kliknij **⚙️**, a potem **Zobacz wszystkie ustawienia**.
4. Na karcie **Ogólne** znajdź sekcję **Podpis** i kliknij **Utwórz nowy**.
5. Nadaj podpisowi nazwę i wklej stopkę: Ctrl+V.
6. Wybierz ten podpis dla nowych wiadomości oraz dla odpowiedzi i przekazywania.
7. Na dole strony kliknij **Zapisz zmiany**.

Nie wklejaj samego kodu, bo Gmail pokaże go jako zwykły tekst.

## 8. Wyślij test

- [ ] Grafika jest widoczna na adresie w Gmailu.
- [ ] Grafika jest widoczna na adresie spoza Gmaila, najlepiej w Outlooku.
- [ ] Stopka mieści się na ekranie telefonu.
- [ ] Linki do strony, telefonu i e-maila działają.

## Jak wymienić grafikę

Permalink zawsze pokazuje tę wersję pliku, z której został skopiowany. Samo wgranie nowej grafiki nie zmieni więc stopki.

1. Wgraj nową grafikę (krok 4) i skopiuj jej link (krok 5).
2. Podmień link w pliku HTML (krok 6).
3. Usuń starą stopkę z podpisu w Gmailu i wklej nową (krok 7).

Starego pliku nie musisz usuwać. Nie usuwaj repozytorium, nie zmieniaj jego nazwy ani nie ustawiaj go jako prywatne, bo grafika może zniknąć także z wysłanych wcześniej maili.

## Gdy coś nie działa

| Problem | Co zrobić |
| --- | --- |
| Link pokazuje błąd 404 | Sprawdź, czy repozytorium jest publiczne: **Settings → General → Danger Zone → Change visibility**. |
| Zamiast grafiki otwiera się strona GitHuba | Link zawiera `/blob/`. Wróć do kroku 5 i dopisz `?raw=true`. |
| W Gmailu widać kod | Skopiuj stopkę z przeglądarki, a nie z Notatnika. |
| Grafika ma zły rozmiar | Popraw szerokość w pliku HTML i wklej stopkę ponownie. Nie zmieniaj rozmiaru w Gmailu. |
| Zamiast polskich liter widać dziwne znaki | Zapisz plik HTML z kodowaniem UTF-8. |
| Odbiorca nie widzi grafiki | Poproś, żeby włączył wyświetlanie obrazów w swojej poczcie. |
