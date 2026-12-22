# Krzyżówki panoramiczne — strona do rozwiązywania

Strona jest publiczna, ale treść każdej krzyżówki (diagram z określeniami) jest zaszyfrowana; klucz jest w linku
(`nazwa.html#k=…`), który otrzymują zaproszeni. Rozwiązania nie ma w plikach w żadnej postaci — tylko suma kontrolna
`sól + rozwiązanie`, dzięki czemu przycisk „Sprawdź” działa w przeglądarce i nic nie zdradza.

Rozwiązywanie: kliknij kratkę; **mała litera** wypełnia i idzie w prawo (hasło poziome), **duża** (Shift albo
CapsLock) — w dół (hasło pionowe). Backspace czyści, Tab przechodzi do następnej pustej kratki.

Strony buduje się w prywatnym repozytorium generatora: `python3 -m xw.strona --cel <to repozytorium> --publikuj`.
