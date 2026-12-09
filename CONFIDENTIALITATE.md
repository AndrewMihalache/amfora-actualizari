# Amfora – politica de confidențialitate

Amfora este un program de calculator (Windows) pentru gestiunea unui magazin: recepția mărfii (NIR), prețuri, documente. Programul rulează pe calculatorul magazinului; datele lui stau într-o bază de date locală, pe același calculator.

## Ce face Amfora cu contul Google

Amfora cere un singur drept: **„doar fișierele Google Drive pe care le folosești cu această aplicație”** (`drive.file`). Cu el, programul:

- face în contul Google Drive al magazinului un folder numit „Amfora”;
- urcă acolo copiile de siguranță ale bazei de date a magazinului (arhive ZIP criptate cu parolă);
- păstrează ultimele 30 de copii și le șterge pe cele mai vechi, tot doar dintre cele făcute de el.

Amfora **nu vede, nu citește și nu modifică** niciun alt fișier din Google Drive și nu folosește alte date ale contului Google (e-mail, contacte, calendar etc.).

## Unde ajung datele

- Copiile de siguranță ajung doar în Google Drive-ul magazinului și pe calculatorul magazinului.
- Amfora nu trimite date către autorul programului sau către alte servere.
- Cheia de acces la Google Drive se păstrează doar pe calculatorul magazinului, criptată pentru utilizatorul Windows (DPAPI).
- Parola contului Google nu trece prin Amfora: conectarea se face pe pagina Google, în browser.

## Cum se retrage accesul

- din Amfora: Setări → Google Drive → „Deconectează”;
- din contul Google: <https://myaccount.google.com/permissions> → Amfora → „Elimină accesul”.

După retragere, copiile deja urcate rămân în Google Drive până le șterge proprietarul contului.

## Modificări

Orice schimbare a acestei politici se publică pe această pagină.

Ultima actualizare: 9 decembrie 2026.
