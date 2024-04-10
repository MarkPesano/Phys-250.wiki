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
From this image we can conclude that earthquakes are most occupant where the tectonic plates shift. The plates are comprised of the earth's crust and the upper most mantle colliding slightly against each other. From the image, we can see that the earthquakes are evenly distributed along the tectonic boundaries.
## Distribution of Magnitudes
In order to visualize the distribution of Magnitudes, we created a histogram of the magnitudes. We used an array from magnitudes of 2-9 in steps of .5. 
```
mybins = np.arange(2,9,0.5)
plt.hist(equakes['mag'],bins = mybins)
plt.yscale('log')
plt.xlabel('scale of earthquake')
plt.ylabel('Number of earthquakes')
```
![image](https://github.com/MarkPesano/Phys-250/assets/156947487/b0ae66d2-d6cc-4c37-aa8e-4f68841b79d1)
From this histogram we can see that there are very few earthquakes that have a magnitude of 8 between 1984-86. We can infer from the histogram that these are not very common, which can be expressed as a percentage of earthquakes with a magnitude of 8. There were roughly 3 earthquakes in those 2 years that had an magnitude of 8, which when divided by the total number of earthquakes, the chance of the intensity to be 8 is a .01 %.
# Mexico City Earthquakes of 1985
In this section we used wget to bring the data from the .csv file. The .csv file provided contained the information taken from a seismograph in Mexico City at the time of the earthquake. The .csv file contains five columns of measurement number, time of measurement, acceleration, velocity, and displacement. 
```
!wget  https://facultyweb.siena.edu/~rfinn/teaching/phys250/mex1985_waveform.csv

seismic = Table.read('mex1985_waveform.csv')
print(seismic)
```
## Plot of the Time Series
In this section we want to create Time Series graphs so we are able to visualize dominant frequencies in our data. We can examine the trends in the acceleration, velocity and displacement versus time graphs. We plotted all three graphs in 1 column to see the common spikes in data. 
```
plt.subplot(3,1,1)
plt.plot(seismic['time'],seismic['accel'])
plt.xlabel('Time (s)')
plt.ylabel('Acceleration')

plt.subplot(3,1,2)
plt.plot(seismic['time'],seismic['vel'])
plt.xlabel('Time (s)')
plt.ylabel('Velocity')

plt.subplot(3,1,3)
plt.plot(seismic['time'],seismic['displ'])
plt.xlabel('Time (s)')
plt.ylabel('Displacement')
```
![image](https://github.com/MarkPesano/Phys-250/assets/156947487/745ca0b9-8a6e-4e63-a5ff-0dfefdb9855f)
From this time series data, we can notice oscillations in all three different time series graphs. The acceleration graph has the most clear oscillations while the displacement and velocity graphs both have blips in their oscillations.  
## Frequency Spectrum of Seismic Data
In this section we use the Fourier transform to plot the spectrum of velocity, acceleration and displacement data. We use the function np.fft in order to call the python based Fourier transform. We want to create to graphs that plot the frequencies extended all the way until the Nyquist frequency and then ended to the Dominant frequencies. These values can be represent in Colab as min and max because in our graph, these two only determine the x values.
```
accelFourier = np.fft.rfft(seismic['accel'])
velFourier = np.fft.rfft(seismic['vel'])
displayFourier = np.fft.rfft(seismic['displ'])
n = len(seismic['time'])
f = np.arange(int(n/2)+1)*(1/((seismic['time'][1]-seismic['time'][0])*(n-1)))

plt.subplot(3,1,1)
plt.plot(f,accelFourier)
plt.ylabel('Acceleration')

plt.subplot(3,1,2)
plt.plot(f,velFourier)
plt.ylabel('Velocity')

plt.subplot(3,1,3)
plt.plot(f,displayFourier)
plt.ylabel('Label')
```
This is the graph that extends to the Nyquist value.
![image](https://github.com/MarkPesano/Phys-250/assets/156947487/eb3f879c-4d12-4480-b781-2cd7241dbc52)

This is the graph that extends to the Dominant value.
![image](https://github.com/MarkPesano/Phys-250/assets/156947487/e2a6c29c-f43e-4975-9d6c-7127ddb557e3)
 From this graph, we can see that the amplitude is at a maximum when the frequency is .5 and from 0 to .5 is where large amplitudes can be seen in the graph. The frequencies between Acceleration and Velocity are fairly similar as they both have increasing amplitudes until they reach the frequency of .5. The displacement frequencies are all extremely large compared to the other two graphs. 
# Recommending Changes in Building Codes 
As we look at Mexico City after the earthquakes, many buildings were damaged and that is due to the fact that high buildings are more affected by longer periods. In our lab the period was .3 seconds and the frequency was 3.3. When we follow the scaling relation between the frequency and the number of stories of the building, we can see which building would survive.
```
$$ f_0 = \frac{10}{N_{stories}} $$
```
As we ascend in number of stories, we quickly see the number getting close to our resonate value, once we get to 3 we are at the frequency of the earthquake. 
If I were in charge of the building code violations I would limit the permit to three stories high because of the constant vulnerability to earthquakes. The graph of longitude Vs. Latitude shows that they are sandwiched near two different plate boundaries. I believe that keeping the city to a three story limit is the perfect plan to obtain safety. 