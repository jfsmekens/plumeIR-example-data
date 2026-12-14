# plumeIR example data

Measured spectra for the examples of [plumeIR](https://github.com/jfsmekens/plumeIR):
one series per measurement geometry. The archives are the assets of each
release; plumeIR downloads and checks them itself:

```bash
plumeIR example-data layer emission solar
```

or from Python, `plumeIR.example_data.fetch_example_data("layer", "data")`.
Run either from the root of a plumeIR clone: each archive unpacks into
`data/`, where the example configs (`examples/*.ini`) look for it.

| Dataset | Archive | Contents | Example config |
|---|---|---|---|
| layer | `layer_2021-08-11.zip` (26 MB) | MIDAC, plume in front of a lava source, Fagradalsfjall, 2021-08-11: 418 spectra and a self spectrum | `examples/layer.ini` |
| emission | `emission_2019-09-11.zip` (253 MB) | Bruker, plume against the sky, Stromboli, 2019-09-11: 300 spectra, two blackbody and one clear-sky spectrum | `examples/emission.ini` |
| solar | `solar_2021-08-12_set2.zip` (34 MB) | MIDAC, hand-tracked solar occultation, Geldingadalir (Fagradalsfjall), 2021-08-12, set 2: 556 spectra | `examples/solar.ini` |

## Licence

The spectra are licensed under [CC BY 4.0](LICENSE). When you use them, cite
plumeIR and the paper given in each archive's `README.txt`.
