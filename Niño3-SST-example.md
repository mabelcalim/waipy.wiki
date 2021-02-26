# Niño 3 example 

### Let's open  and understand NINO3 data

data from [Torrence and Compo (1993)](https://psl.noaa.gov/people/gilbert.p.compo/Torrence_compo1998.pdf)

- data description

Niño 3 SST index is defined as the seasonal SST averaged over central Pacific (5˚S-5˚N,90˚-150˚W)

Data for 1871-1996 are from an area average of the U.K.Met Office GISST2.3 (Rayner et al.1996), while data for January-June 1997 are from the Climate Prediction Center (CPC) optimmally interpolated Niño3 SST index (courtesy of D.Garrett at CPS, NOAA).

`!ls ../../lib/waipy/data/txt`

### 1) waipy.load_txt
    
      archive = file.txt
      dt      = data sampling
      date1   = data initial time"
      N =504      # the time series of length N.
      dt = 1/4    # amount of time between each time series value, i.e. the sampling time.
      seasonal data 1/4 year - 4 measures in 1 year
  
      T1 = 1871.  # start time

`data,time = waipy.load_txt('../../lib/waipy/data/txt/sst_nino3.dat',dt,T1)`

### 2)  waipy.normalize

Normalize function by  mean/sqrt(variance)

`data_norm = waipy.normalize(data)`

### 3)  waipy.cwt (CONTINUOUS  WAVELET TRANSFORM)

     PAD = if set to 1 (default is 0), pad time series with enough zeroes to get
         N up to the next higher power of 2. This prevents wraparound
         from the end of the time series to the beginning, and also
         speeds up the FFT's used to do the wavelet transform.
         This will not eliminate all edge effects (see COI below).

    DJ = the spacing between discrete scales. Default is 0.25.
         A smaller # will give better scale resolution, but be slower to plot.

    S0 = the smallest scale of the wavelet.  Default is 2*DT.

    J1 = the # of scales minus one. Scales range from S0 up to S0*2^(J1*DJ),
        to give a total of (J1+1) scales. Default is J1 = (LOG2(N DT/S0))/DJ.

    MOTHER = the mother wavelet function.
             The choices are 'MORLET', 'PAUL', or 'DOG'

    PARAM = the mother wavelet parameter.
            For 'MORLET' this is k0 (wavenumber), default is 6.
            For 'PAUL' this is m (order), default is 4.
            For 'DOG' this is m (m-th derivative), default is 2.


    PERIOD = the vector of "Fourier" periods (in time units) that corresponds
           to the SCALEs.

    SCALE = the vector of scale indices, given by S0*2^(j*DJ), j=0...J1
            where J1+1 is the total # of scales.

    COI = if specified, then return the Cone-of-Influence, which is a vector
        of N points that contains the maximum period of useful information
        at that particular time.
        Periods greater than this are subject to edge effects.
        This can be used to plot COI lines on a contour plot by doing:

              contour(time,log(period),log(power))
              plot(time,log(coi),'k')

    
    pad = 1         # pad the time series with zeroes (recommended)
    dj = 0.25       # this will do 4 sub-octaves per octave
    s0 = 2*dt       # this says start at a scale of 6 months if dt =annual
    j1 = 7/dj       # this says do 7 powers-of-two with dj sub-octaves each
    lag1 = 0.72     # lag-1 autocorrelation for red noise background
    param = 6
    mother = 'Morlet'

`result = waipy.cwt(data_norm, dt, pad, dj, s0, j1, lag1, param, mother='Morlet',name='Nino3')`

### 4) waipy.wavelet_plot
       
       var='NINO3 Sea Surface Temperature (seasonal)'
       #time from waipy.load_txt 
       #data normalize
       dtmin = 0.25/8    # dt/n of suboctaves

`waipy.wavelet_plot(var, time, data_norm, dtmin, result)`

![Nino3 wavelet plot](https://github.com/mabelcalim/waipy/blob/master/examples/figs/NINO3%20Sea%20Surface%20Temperature%20(seasonal).png)