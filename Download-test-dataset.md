Use the step `loaddata` to download the full single cell images dataset:

```bash
cvapipe_analysis loaddata run --staging /path/to/staging/folder --test
```

By default this will download 12 random cells per structure. You can specify a different number of cells per structure with the flag `--ncells`. For example, use 

```bash
cvapipe_analysis loaddata run --staging /path/to/staging/folder --test --ncells 5
```

to download 5 cells per structure.
