# La Scelta Perfetta e il Voto Duale

[Read in English](README.md)

Come cambia una scelta collettiva se ogni votante indica sia cosa vuole di più, sia cosa vuole di meno?

Nel **Voto Duale (VD)** ogni scheda valida assegna **+1 a un’opzione** e **−1 a un’altra**. Per ogni opzione si contano separatamente preferenze positive e rifiuti. Il saldo si ottiene sottraendo i rifiuti dalle preferenze positive. **La Scelta Perfetta (LSP)** descrive la procedura collettiva più ampia in cui si usa questa scheda.

## Rifai i conti in due minuti

Apri le [sei schede fittizie](examples/ballots.csv). Conta i +1 e i −1 per A, B e C, poi confronta i tuoi conteggi con i [risultati attesi](examples/expected-results.csv).

| Opzione | Preferenze +1 | Rifiuti −1 (conteggio) | Segni totali | Saldo | Energia neutra |
| :--- | ---: | ---: | ---: | ---: | ---: |
| A | 3 | 3 | 6 | 0 | 6 |
| B | 2 | 3 | 5 | −1 | 4 |
| C | 1 | 0 | 1 | +1 | 0 |

Se conti solo le preferenze positive, **A arriva prima**. Se conti entrambi i segni, **C ha il saldo più alto**. L’esempio mostra come può cambiare la classifica; non dimostra che una regola sia preferibile in ogni situazione. Il paper chiama Energia totale (T) la somma di preferenze e rifiuti ed Energia perfetta (X) il saldo. L’Energia neutra (Y) è T − |X|. Qui i rifiuti sono espressi come conteggio; nella formula del paper il contributo negativo ha il segno meno.

Questa bozza illustra scheda e conteggio. Non specifica l’intera procedura LSP, la gestione dei pareggi o il funzionamento di una piattaforma di voto.

## Discutiamo il metodo

Se i conti non ti tornano, porta le schede e il tuo conteggio. Se vuoi confrontare due metodi, parti dalle stesse schede quando è possibile e spiega quali ipotesi hai cambiato.

## Approfondisci

- [La Scelta Perfetta: il Voto Duale](https://www.lasceltaperfetta.it/info-metodo-e-progetto/il-voto-duale/)
- [Gioco dei Voti](https://giocodeivoti.it/gdv/): il progetto civico più ampio
- [Paper: La Scelta Perfetta e il Voto Duale: un Nuovo Paradigma per Decisioni Democratiche](https://uis.world/6-ita.pdf), Emanuele Nusca, 31 marzo 2025.

- [Manuale de La Scelta Perfetta (2017, 16 lingue)](https://www.lasceltaperfetta.it/info-metodo-e-progetto/manuale-uso/)
- [Paper in inglese su Zenodo (DOI: 10.5281/zenodo.25096165)](https://doi.org/10.5281/zenodo.25096165)
