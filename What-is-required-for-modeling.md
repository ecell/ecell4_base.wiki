## Optimization
### Parameter sweep
### Parameter optimization
### Equation determination
## Import and export
### Format
SBML, BioNetGen, Kappa
### Pushing models to a repository
## Database connection
### Fetching annotations

```python
>>> from ecell4.core import Species
>>> sp = Species("RpsA")
>>> sp.set_attribute("bnumber", "b0911")
>>> from ecell4.extra import db
>>> db.description(sp, dbtype="kegg")
'rpsA, 30S ribosomal subunit protein S1.'
```

### Accessing references (evidences)
### Fetching entries and generating components
### Fetching models
## Analysis and visualization
### Visualizing components

```python
>>> from ecell4.core import Species
>>> sp = Species("EGFR(Y1068=P^1).Grb2(SH2^1)")
>>> rr = create_unbinding_reaction_rule(
... Species("EGFR(Y1068=P^1).Grb2(SH2^1)"),
... Species("EGFR(Y1068=P)"), Species("Grb2(SH2)"), 1.0)
>>> from ecell4.util import viz
>>> viz.diagram(sp)
>>> viz.diagram(rr)
```

### Visualizing a model