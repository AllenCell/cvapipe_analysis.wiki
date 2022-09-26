After getting the data loaded to your `staging/loaddata` folder, see below how to run each step of `cvapipe_analysis`. Keep in mind that these steps are controlled via a [configuration file](https://github.com/AllenCell/cvapipe_analysis/wiki/Configuration-file) that can be found in your staging folder. To learn more about the configuration file and the parameters in it, please see this.

1. Compute features

This step will extract single cell features, including the spherical harmonics coefficients as specified in the configuration file.

```bash
python computefeatures run --staging /path/to/staging/folder
```

2. Preprocessing

The preprocessing included mitotic cells removal and outlier detection. These filtering can be turn off in the configuration file.

```bash
python preprocessing run --staging /path/to/staging/folder
```

3. Shape modes

This step will use the spherical harmonics coefficients to compute the shape space of the input dataset. Shape space details like the number of shape modes and map points, can be changed in the configuration file.

```bash
python shapemode run --staging /path/to/staging/folder
```

4. Parameterization

This step will create the PILR representation for each cell.

```bash
python parameterization run --staging /path/to/staging/folder
```

5. Aggregation

This step will generate the average PILRs and average morphed cells per structure.

```bash
python aggregation run --staging /path/to/staging/folder
```

6. Correlation

This step will compute correlations between all pairs of cells in the same region of shape space.

```bash
python correlation run --staging /path/to/staging/folder
```

7. Stereotypy

This step computed stereotypy values per structure.

```bash
python stereotypy run --staging /path/to/staging/folder
```

8. Concordance

This step computed concordance values per pairs of structures.

```bash
python concordance run --staging /path/to/staging/folder
```