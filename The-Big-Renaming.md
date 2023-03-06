# The Big Renaming

## Renaming in AbstractAlgebra 0.28

| OLD | NEW |
| --- | --- |
| PolynomialRing | polynomial_ring |
| PowerSeriesRing | power_series_ring |
| LaurentSeriesRing | laurent_series_ring |
| LaurentSeriesField | laurent_series_field |
| FractionField | fraction_field |
| NumberField | number_field |
| | |
| PolyElem | PolyRingElem |
| NCPolyElem | NCPolyRingElem |
| MPolyElem | MPolyRingElem |
| UnivPolyElem | UniversalPolyRingElem |
| LaurentPolyElem | LaurentPolyRingElem |
| LaurentMPolyElem | LaurentMPolyRingElem |
| | |
| UnivPolyRing | UniversalPolyRing |
| | |
| ResF | ResidueFieldElem |
| ResField | ResidueField |
| Res | ResidueRingElem |
| ResRing | ResidueRing |
| | |
| Rat | RationalFunctionFieldElem |
| | |
| AbsSeriesRing | AbsPowerSeriesRing |
| AbsSeriesElem | AbsPowerSeriesRingElem |
| RelSeriesRing | RelPowerSeriesRing |
| RelSeriesElem | RelPowerSeriesRingElem |
| | |
| FreeAssociativeAlgebra | free_associative_algebra |


## Renaming in Nemo 0.33

**WARNING: FqPolyRing is both an old and a new type name :-(**

| OLD | NEW |
| --- | --- |
| fmpz | ZZRingElem |
| fmpz_mat | ZZMatrix |
| fmpz_mpoly | ZZMPolyRingElem |
| fmpz_poly | ZZPolyRingElem |
| | |
| fmpq | QQFieldElem |
| fmpq_mat | QQMatrix |
| fmpq_mpoly | QQMPolyRingElem |
| fmpq_poly | QQPolyRingElem |
| | |
| fmpz_mod | ZZModRingElem |
| fmpz_mod_mat | ZZModMatrix |
| fmpz_mod_poly | ZZModPolyRingElem |
| | |
| nmod | zzModRingElem |
| nmod_mat | zzModMatrix |
| nmod_mpoly | zzModMPolyRingElem |
| nmod_poly | zzModPolyRingElem |
| | |
| fq_default | FqFieldElem |
| fq_default_mat | FqMatrix |
| fq_default_mpoly | FqMPolyRingElem |
| fq_default_poly | FqPolyRingElem |
| | |
| gfp_fmpz_elem | FpFieldElem |
| gfp_fmpz_mat | FpMatrix |
| gfp_fmpz_mpoly | FpMPolyRingElem |
| gfp_fmpz_poly | FpPolyRingElem |
| | |
| gfp_elem | fpFieldElem |
| gfp_mat | fpMatrix |
| gfp_mpoly | fpMPolyRingElem |
| gfp_poly | fpPolyRingElem |
| | |
| fq | FqPolyRepFieldElem |
| fq_mat | FqPolyRepMatrix |
| fq_poly | FqPolyRepPolyRingElem |
| | |
| fq_nmod | fqPolyRepFieldElem |
| fq_nmod_mat | fqPolyRepMatrix |
| fq_nmod_mpoly | fqPolyRepMPolyRingElem |
| fq_nmod_poly | fqPolyRepPolyRingElem |
| | |
| FlintIntegerRing | ZZRing |
| FmpzMatSpace | ZZMatrixSpace |
| FmpzMPolyRing | ZZMPolyRing |
| FmpzPolyRing | ZZPolyRing |
| | |
| FlintRationalField | QQField |
| FmpqMatSpace | QQMatrixSpace |
| FmpqMPolyRing | QQMPolyRing |
| FmpqPolyRing | QQPolyRing |
| | |
| FmpzModRing | ZZModRing |
| FmpzModMatSpace | ZZModMatrixSpace |
| FmpzModPolyRing | ZZModPolyRing |
| | |
| NmodRing | zzModRing |
| NmodMatSpace | zzModMatrixSpace |
| NmodMPolyRing | zzModMPolyRing |
| NmodPolyRing | zzModPolyRing |
| | |
| FqDefaultFiniteField | FqField |
| FqDefaultMatSpace | FqMatrixSpace |
| FqDefaultMPolyRing | FqMPolyRing |
| FqDefaultPolyRing | FqPolyRing
| | |
| GaloisFmpzField | FpField |
| GaloisFmpzMatSpace | FpMatrixSpace |
| GFPFmpzMPolyRing | FpMPolyRing |
| GFPFmpzPolyRing | FpPolyRing |
| | |
| GaloisField | fpField |
| GFPMatSpace | fpMatrixSpace |
| GFPMPolyRing | fpMPolyRing |
| GFPPolyRing | fpPolyRing |
| | |
| FqFiniteField | FqPolyRepField |
| FqMatSpace | FqPolyRepMatrixSpace |
| FqPolyRing | FqPolyRepPolyRing |
| | |
| FqNmodFiniteField | fqPolyRepField |
| FqNmodMatSpace | fqPolyRepMatrixSpace |
| FqNmodMPolyRing | fqPolyRepMPolyRing |
| FqNmodPolyRing | fqPolyRepPolyRing |
| | |
| fmpq_abs_series | QQAbsPowerSeriesRingElem |
| fmpq_rel_series | QQRelPowerSeriesRingElem |
| FmpqAbsSeriesRing | QQAbsPowerSeriesRing |
| FmpqRelSeriesRing | QQRelPowerSeriesRing |
| | |
| fmpz_abs_series | ZZAbsPowerSeriesRingElem |
| fmpz_rel_series | ZZRelPowerSeriesRingElem |
| FmpzAbsSeriesRing | ZZAbsPowerSeriesRing |
| FmpzRelSeriesRing | ZZRelPowerSeriesRing |
| | |
| fmpz_laurent_series | ZZLaurentSeriesRingElem |
| FmpzLaurentSeriesRing | ZZLaurentSeriesRing |
| | |
| fmpz_mod_abs_series | ZZModAbsPowerSeriesRingElem |
| fmpz_mod_rel_series | ZZModRelPowerSeriesRingElem |
| FmpzModAbsSeriesRing | ZZModAbsPowerSeriesRing |
| FmpzModRelSeriesRing | ZZModRelPowerSeriesRing |
| | |
| fq_default_abs_series | FqAbsPowerSeriesRingElem |
| fq_default_rel_series | FqRelPowerSeriesRingElem |
| FqDefaultAbsSeriesRing | FqAbsPowerSeriesRing |
| FqDefaultRelSeriesRing | FqRelPowerSeriesRing |
| | |
| fq_abs_series | FqPolyRepAbsPowerSeriesRingElem |
| fq_rel_series | FqPolyRepRelPowerSeriesRingElem |
| FqAbsSeriesRing | FqPolyRepAbsPowerSeriesRing |
| FqRelSeriesRing | FqPolyRepRelPowerSeriesRing |
| | |
| fq_nmod_abs_series | fqPolyRepAbsPowerSeriesRingElem |
| fq_nmod_rel_series | fqPolyRepRelPowerSeriesRingElem |
| FqNmodAbsSeriesRing | fqPolyRepAbsPowerSeriesRing |
| FqNmodRelSeriesRing | fqPolyRepRelPowerSeriesRing |
| | |
| gfp_abs_series | fpAbsPowerSeriesRingElem |
| gfp_rel_series | fpRelPowerSeriesRingElem |
| GFPAbsSeriesRing | fpAbsPowerSeriesRing |
| GFPRelSeriesRing | fpRelPowerSeriesRing |
| | |
| gfp_fmpz_abs_series | FpAbsPowerSeriesRingElem |
| gfp_fmpz_rel_series | FpRelPowerSeriesRingElem |
| GFPFmpzAbsSeriesRing | FpAbsPowerSeriesRing |
| GFPFmpzRelSeriesRing | FpRelPowerSeriesRing |
| | |
| nmod_abs_series | zzModAbsPowerSeriesRingElem |
| nmod_rel_series | zzModRelPowerSeriesRingElem |
| NmodAbsSeriesRing | zzModAbsPowerSeriesRing |
| NmodRelSeriesRing | zzModRelPowerSeriesRing |



## Renaming in Hecke 0.18

| OLD | NEW |
| --- | --- |
| AbsSpace | AbstractSpace |
| AbsSpaceMor | AbstractSpaceMor |
| AbsLat | AbstractLat |
| TorQuadMod | TorQuadModule |
| TorQuadModElem | TorQuadModuleElem |
| TorQuadModMor | TorQuadModuleMor |
| LatticeDB | LatDB |
| NfLattice | NfLat |
| genera | Zgenera |
| GenusHerm | HermGenus |
| LocalGenusHerm | HermLocalGenus |
| GenusQuad | QuadGenus |
| LocalGenusQuad | QuadLocalGenus |
| genera_hermitian | hermitian_genera |
| local_genera_hermitian | hermitian_local_genera |
| genera_quadratic | quadratic_genera |
| local_genera_quadratic | quadratic_local_genera |


## Renaming in Oscar 0.12

| OLD | NEW |
| --- | --- |
| MPolyElem_dec | MPolyDecRingElem |
| MPolyRing_dec | MPolyDecRing |
| MPolyLocalizedRingElem | MPolyLocRingElem |
| MPolyLocalizedRing | MPolyLocRing |
| MPolyQuoElem | MPolyQuoRingElem |
| MPolyQuo | MPolyQuoRing |
| MPolyQuoLocalizedRingElem | MPolyQuoLocRingElem |
| MPolyQuoLocalizedRing | MPolyQuoLocRing |
| SubQuoElem | SubquoModuleElem |
| SubQuo | SubquoModule |
| SubQuoElem_dec | SubquoDecModuleElem |
| SubQuo_dec | SubquoDecModule |
