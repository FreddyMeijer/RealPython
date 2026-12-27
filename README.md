# RealPython

Deze repository bevat mijn aantekeningen, voorbeelden en opdrachten uit de
lessen van [Real Python](https://realpython.com/). Ik gebruik Jupyter notebooks
om nieuwe Python-concepten te oefenen en vast te leggen.

## Inhoud

- [`notes/building-systems-with-classes.ipynb`](notes/building-systems-with-classes.ipynb)
  - Klassen en objecten
  - De `__init__`-constructor
  - Attributen en methoden
  - De `__str__`-methode
  - `for`-loops
  - Overerving en `super()`
  - Eigen uitzonderingen
  - `try`/`except`
  - Een oefening met een dierenfamilie
  - Dataklasses met `@dataclass`
  - Verschillen tussen dataklasses en standaardklassen
  - Automatische `__repr__` en `__eq__` in dataklasses
  - Handmatige implementatie van `__repr__` en `__eq__`
  - Alternatieven voor dataklasses
- [`notes/read and write files.ipynb`](notes/read%20and%20write%20files.ipynb)
  - Bestanden openen en sluiten
  - Context managers
  - `mode` en `encoding`
  - Bestanden lezen en schrijven
  - De cursor verplaatsen met `seek()`
  - Tekst toevoegen met `append`

De map `data/` bevat gegevens voor de oefeningen, waaronder
`bestand_1.txt` voor het notebook over lezen en schrijven van bestanden.

## Notebook openen

Voor het openen en uitvoeren van de notebooks heb je Python en Jupyter Notebook
of JupyterLab nodig.

Installeer JupyterLab bijvoorbeeld met:

```bash
pip install jupyterlab
```

Start vervolgens JupyterLab vanuit de hoofdmap van de repository:

```bash
jupyter lab
```

Open daarna het gewenste notebook in de map `notes/`.

## Repositorystructuur

```text
RealPython/
├── data/       # Gegevens voor oefeningen
├── notes/      # Jupyter notebooks met aantekeningen en voorbeelden
└── README.md   # Deze uitleg
```
