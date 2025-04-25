# Measurement Noise Floor

Measurement noise floor estimation is the second most important feature of Chirplab, after the actual measurement results. Noise impacts all measurements, and can be particularly difficult to separate from distortion products when trying to measure distortion close to the noise floor of the measurement system. Audio measurement software will often include RMS noise level with different weightings as a dedicated measurement, or will occasionally include noise floor in context alongside measurement results, but will almost never indicate the effective noise floor of the measurement itself.

Chirplab uses a unique approach of taking a sample of the system idle channel noise and passing it through the same calculations as the chirp response signal to estimate the minimum output level that you could expect to be able to measure with that measurement system or setup.

![noise signal taken from full input signal](img/noise-signal.png)

This can help you quickly asses whether the measurements that you take are producing meaninful data. This page will provide a few examples to show how measurement noise floor estimates are calculated and how they can be interpreted in the context of different measurements and test setups.

<br>

### Noise floor estimation

The Frequency Response measurement process is straightforward, and a measurement noise floor estimate shows how effective the [Farina method](Chirp-analysis) can be in reducing the impact of noise on the measurement. The measurement starts by calculating the raw impulse response of the system, then applies a window to the impulse response, and transforms the impulse response into the frequency domain to produce the measurement output.

![frequency response calculation](img/fr-process.png)

The frequency response noise floor is estimated by instead taking a section of silence preceeding the chirp in the response signal, and using that in place of the chirp response signal

![frequency response noise floor calculation](img/fr-noise-process.png)

The resulting measurement noise floor estimation shows the noise *in the same context* as the actual frequency response result

![frequency response with estimated noise floor](img/fr-noise-floor.png)

This method allows you to quickly assess the impact that noise has on measurement results and determine whether the data that a measurement produces is valid. The  frequency reponse measurement has less than 20dB margin from the noise floor at 20Hz, so the data may not be reliable at the lowest frequencies.

Estimating the measurement noise floor can also help show the effectiveness of different measurement parameters or processing. Skipping the windowing step in the frequency response measurement results in ripples below 50Hz, which correlates with a 10-15dB broadband degradation in the noise floor and a measurement to noise floor margin of less than 20dB

![frequency response process without windowing](img/raw-fr-process.png)

![frequency response noise floor comparison](img/fr-noise-comparison.png)

<br>

One area where measurement noise floor estimation can be very illuminating is in distortion measurements. Microphones intended for speaker and room measurment use cases usually have a flat frequency response and are calibrated to accurately measure SPL, but they often have poor noise performance. When measuring speaker distortion with a noisy mic or with the microphone too far from the speaker, the distortion products can be buried in the noise floor of the system, and most measurement software will present the distortion results without any indication that the data is invalid


