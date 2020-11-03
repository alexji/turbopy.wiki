# Turbospectrum Documentation

## How to run Turbospectrum
* create parameter file
* run `babsma_lu` to create continuous opacity file
* run `bsyn_lu` to create synthetic spectrum

## Turbospectrum parameters

### `basbma_lu`
```
'LAMBDA_MIN': <min wavelength>
'LAMBDA_MAX': <max wavelength>
'LAMBDA_STEP': <wavelength step>
'MODELINPUT': <model atmosphere file>
'MARCS-FILE': <We always use MARCS here, so .true.>
'MODELOPAC': <opacity filename, this is the output>
'METALLICITY': <[M/H]?>
'ALPHA/Fe': <[alpha/Fe]?>
'HELIUM': <helium abundance, [He/H]?>
'R-PROCESS': <[r/Fe]?>
'S-PROCESS': <[s/Fe]?>
'INDIVIDUAL ABUNDANCES': '0'
'XIFIX': 'T'
<put microturbulence here, e.g. '1.0'>
```

### `bsyn_lu`
All the things from `babsma_lu` adding
```
'INTENSITY/FLUX': <Use Flux for synthetic spectrum>
'COS(THETA)': <use '1.00'>
'MODELOPAC:' <path to the file from babsma_lu>
'RESULTFILE:' <path to synthetic spectrum output>
'INDIVIDUAL ABUNDANCES': '<number of abundances>'
<Z> <xfe, I think>
'ISOTOPES:'
<isotope, e.g. 3.006> <fraction, e.g. 0.075>
'NFILES': <number of linelists>
<linelist paths>
'SPHERICAL:' <T/F>
<some numbers I don't know what they are>
```

The default output columns are wavelength, normalized flux, and an overall flux

A note on `input.f` as I was reading (move later)
* `'SCATTFRAC'` is a value between 0.0 and 1.0 that determines the fraction of line opacity that is scattering rather than absorption. The default is 0.0. I don't understand how this works exactly, I guess it is to allow scattering in the line rather than as pure absorption, but it just gets put in arbitrarily?

