# The Perfect Choice & the Dual Vote

[Leggi in italiano](README.it.md)

How does a group decision change when each voter records what they want most and what they want least?

In the Dual Vote (*Voto Duale*, VD), each valid ballot gives **+1 to one option** and **−1 to a different option**. Add the positive and negative marks separately for each option. The net score is the positive count minus the rejection count. *The Perfect Choice* (*La Scelta Perfetta*, LSP) describes the wider collective decision procedure in which this ballot is used.

## Reproduce the result in two minutes

Open [six fictional ballots](examples/ballots.csv). Count the +1 and −1 marks for A, B and C, then compare your totals with the [expected results](examples/expected-results.csv).

| Option | +1 marks | −1 marks (count) | Total marks | Net score | Neutral Energy |
| :--- | ---: | ---: | ---: | ---: | ---: |
| A | 3 | 3 | 6 | 0 | 6 |
| B | 2 | 3 | 5 | −1 | 4 |
| C | 1 | 0 | 1 | +1 | 0 |

Counting only the positive marks, **A ranks first**. Counting both signs, **C has the highest net score**. This example shows how the ranking can change; it does not establish that one rule is preferable in every setting. The paper calls total marks Total Energy (T) and the net score Perfect Energy (X). Neutral Energy (Y) is T − |X|. The rejection column above is shown as a count; in the paper’s algebra the negative contribution is signed.

This draft illustrates the ballot and tally. It does not specify the full LSP procedure, tie resolution or a production voting platform.

## Discuss the method

If you find a discrepancy, share the ballots and your tally. If you compare voting rules, apply them to the same ballots where possible, and say which assumptions you changed.

## Go further

- [La Scelta Perfetta: the Dual Vote](https://www.lasceltaperfetta.it/info-metodo-e-progetto/il-voto-duale/)
- [Gioco dei Voti](https://giocodeivoti.it/gdv/): the wider civic project
- [Research paper: The Perfect Choice and The Dual Vote: A New Paradigm for Democratic Decisions](https://uis.world/6-eng.pdf), Emanuele Nusca, 31 March 2025, pp. 5 and 7–8 for the tally.

- [La Scelta Perfetta manual (2017, 16 languages)](https://www.lasceltaperfetta.it/info-metodo-e-progetto/manuale-uso/)
- [Cite the English paper on Zenodo (DOI: 10.5281/zenodo.25096165)](https://doi.org/10.5281/zenodo.25096165)
