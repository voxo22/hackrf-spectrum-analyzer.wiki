The spectrum chart shows the relationship between frequency and amplitude of the signal. You can choose from 4 different curves:

* REALTIME - white
* PEAK - green
* AVERAGE - yellow
* MAX HOLD - red

All can be displayed simultaneously. The speed of drawing the curves on the screen depends on the total frequency range. Their detail depends on the total number of points (FFT bins), each of which is a representative of a separate sample of the amplitude level at a given frequency.

The more points, the more detailed the graph, but at large frequency ranges also less clear. It is ideal to achieve a number of points (FFT bins) that corresponds to the width of the display on your screen. For example, a screen with a resolution of 1280 horizontal points has an ideal display with a number of samples (FFT bins) of 1000 - 1500. Information about the number of FFT bins is displayed in the info window at the bottom right of Waterfall. The total number of FFT bins on the graph is directly dependent on the RBW parameter. By adjusting this parameter, you can influence the detail of the curves.

A special case of display is "PERSISTENT", which expresses the representation of certain frequencies over time. Individual times of representation are color-coded. The longer a signal is present at a certain frequency, the "redder" the coloration. Sporadic signals are dark blue to black.