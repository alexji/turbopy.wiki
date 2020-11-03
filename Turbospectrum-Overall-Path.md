This is from Alex's reading of the code, may not be correct.

There is a lot of stuff with molecules in most parts that I do not quite understand.

* Step 1: call `babsma_lu`, program in `babsma.f`
  * Use the model atmosphere to compute continuous opacity in 1 angstrom chunks
  * I think there are things with molecules happening 
* Step 2: call `bsyn_lu`, program starts in `bsyn.f`
  * The maximum wavelength array is `lpoint` defined in `spectrum.inc`
  * `bsyn.f` computes the absorption coefficients for every wavelength and depth.
    * Use `readmo.f` to load in output from `babsma_lu`, compute continuous absorption and scattering, interpolate to this wavelength grid
    * It loops through all the lines in the linelists and updates arrays `ABSO`, `ABSOS`
      * Use `depth.f` to compute level populations for the line at all depths
      * Then put in a Voigt profile around each line
      * Rounds to 0/stops below `EPS=0.0001`
  * Then the radiative transfer is in `bsynb.f` for spherical and `bsynbplatt.f` for plane parallel
      * Use `ABSO`, `ABSOS`, `ABSOCONT`, `ABSOSCONT` from `bsyn.f`
      * `traneq.f` and `traneqplatt.f` solve the transfer equation with continuum scattering
      * This is just standard 1D radiative transfer as far as I can tell, you compute along different mu's and then integrate to get the flux.
