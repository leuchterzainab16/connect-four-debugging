**Programmabsturz 1**
Zustand des Spielbrettes:
0 1 2 3 4 5 6
_ _ _ _ _ _ _
_ _ _ _ _ _ _
_ _ _ _ _ _ _
_ _ _ _ _ _ _
_ o _ _ _ _ _
x x o _ _ _ _

Eingabe: -1

Fehler: Uncaught (in promise) TypeError: Cannot read properties of undefined (reading '0')
      row[i] = this.fields[r][i];

-------------------------------------------------

**Programmabsturz 2**
Zustand des Spielbrettes:
0 1 2 3 4 5 6
_ _ _ o x _ _
_ _ _ o x _ _
_ _ _ o x _ _
_ _ _ x o _ _
_ _ _ x o _ _
_ _ _ x o _ _

Eingabe: 4

Fehler: Uncaught (in promise) TypeError: Cannot read properties of undefined (reading '0')
      row[i] = this.fields[r][i];

----------------------------------------------------------

**Programmabsturz 3**
Zustand des Spielbrettes:
0 1 2 3 4 5 6
_ _ _ _ _ _ _
_ _ _ _ _ _ _
_ _ _ _ _ _ _
_ _ _ _ _ _ _
_ x _ _ o _ _
_ x _ _ o _ _

Eingabe: 14

Fehler: Uncaught (in promise) TypeError: Cannot read properties of undefined (reading '0')
      row[i] = this.fields[r][i];