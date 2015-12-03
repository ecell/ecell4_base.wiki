## Optimization
### Parameters
### Equations
## Import and export
SBML, BioNetGen, Kappa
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

### Fetching entries and generating components
### Fetching models
## Analysis and visualization
### Visualizing components