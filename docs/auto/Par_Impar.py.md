# Par_Impar.py

- Language: python
- Commit: `5252c5217c5291187bec9f525365fcf1e6208375`

# Par_Impar.py
================

## Resum

Aquest fitxer conté un programa que determina si un número és par o impar. El programa accepta com a entrada un nombre i imprimeix la resposta.

## Entrades y sortides
### Entrades (INPUTS)

*   **Nombre del paràmetre**: `num`
    *   Descripció: Nombre del nombre que s'ha d'introduir per determinar si és par o impar.
*   **Nombre del paràmetre**: `esperat`
    *   Descripció: Espera indicadora de si el número és par (1) o impar (0).

### Sortides (OUTPUTS)

*   **Nom del paràmetre**: `resultat`
    *   Descripció: Resultat de la comparació del nombre amb 0 i 1.
*   **Nom del paràmetre**: `message`
    *   Descripció: Mèssega d'informació que indica si el número és par o impar.

## Funcions
### Par_Impar

#### Paràmetres

*   **num** (Pàrametre d'entrada)
*   **esperat** (Pàrametre d'entrada)

#### Valor de retorn

*   **resultat**: 1 si el nombre és par, 0 si és impar.

## Classes
No hi ha classes definides en aquest fitxer.

## Dependències/imports rellevants
Aquest fitxer no requereix cap importació adicional per funcionar.

## Exemple d'ús

```python
# Codi exemple de com utilitzar el programa
num = int(input("Introduïu un nombre: "))
esperat = 1 if num % 2 == 0 else 0
resultat = "El número és par" if esperat == 1 else "El número és impar"
message = f"El resultat és {esperat} i la messega és {resultat}"
print(message)
```

Aquest codi exemple mostra com utilitzar el programa per determinar si un nombre és par o impar.