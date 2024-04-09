# Earthquakes

# Goal
The goal of this Lab is to analyze the seismic activity of the Mexico City earthquakes in 1985 and determine the dominant frequencies in the surface waves using the Fourier transform. Using these frequencies computed from the Fourier transform, we can compare them to the natural frequencies of 6-15 story building surrounding the epicenter.

# Overview 
The course of this lab examines earthquakes around the world between 1884-86 with magnitudes over 2.5. We first visualized the data and then visualized the distribution of magnitudes. We then took data from a seismograph that was located in Mexico City at the time of the earthquake and then we plotted the amplitude of acceleration, displacement and velocity versus time. Then we determined the frequency Spectrum of the seismic data and plotted the results.

# Earthquakes from 1984-1986
In this section we used wget to bring the data from the .csv file. The .csv file provided contained the information of each earthquake between 1984-86 above magnitude of 2.5.
```
!wget  https://facultyweb.siena.edu/~rfinn/teaching/phys250/earthquakes-1984-1986.csv
from astropy.table import Table
equakes = Table.read('earthquakes-1984-1986.csv')
print(equakes['mag'])
```
## Visualizing the data
In this section we plotted the latitude vs. longitude of the earthquakes provided in the .csv file. We plotted these using plt.scatter and we used the longitude values as x values and latitude values as y values.
```
plt.scatter(equakes['longitude'],equakes['latitude'],s = equakes['mag'])
plt.xlabel('longitude')
plt.ylabel('latitude')
plt.title('Longitude vs. Latitude')

```
![image](https://github.com/MarkPesano/Phys-250/assets/156947487/f39ba3ab-f4f5-4dd1-abd5-f8ebe970f2c1)

## Distribution of Magnitudes

# Mexico City Earthquakes of 1985

## Plot of the Time Series

## Frequency Spectrum of Seismic Data

# Recommending Changes in Building Codes 
