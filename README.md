# ENDIDataR2

<!-- badges: start -->
<!-- badges: end -->

El paquete **ENDIDataR2** contiene los datos de la **Encuesta Nacional sobre Desnutrición Infantil (ENDI) - Ronda 2** para su fácil uso en R.

## Datos incluidos

El paquete incluye 7 conjuntos de datos:

| Dataset | Descripción |
|---------|-------------|
| `dataset_hogar_r2` | Base de hogares |
| `dataset_personas_r2` | Información sociodemográfica y antropométrica |
| `dataset_mef_r2` | Mujeres en edad fértil |
| `dataset_lactancia_r2` | Información de lactancia y alimentación |
| `dataset_salud_ninez_r2` | Información de salud infantil |
| `dataset_desarrollo_r2` | Información de desarrollo infantil |
| `base_maestra_ninez_r2` | Integración de todos los módulos (incluye MEF) |

## Instalación

### Desde GitHub (recomendado)

``` r
remotes::install_github("Aliicooo/ENDIDataR2")
```

## Ejemplos

``` r
library(ENDIDataR2)
head(dataset_hogar_r2)
head(base_maestra_ninez_r2)
```
