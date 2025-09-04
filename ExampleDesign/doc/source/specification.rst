VCO_6G
###################################


The design presented in this documentation focuses on the development of a wideband Voltage-Controlled Oscillator (VCO) intended for integration into a radar transceiver system for breast-cancer detection. The circuit achieves a continuous tuning range from 5.2 GHz to 6.7 GHz, providing the spectral agility required for wideband radar operation. Such wide tuning capability is essential for enhancing image quality in medical radar systems, as it directly contributes to improved spatial resolution and target discrimination.

The oscillator delivers an output amplitude of approximately 100 mV when biased at 100 μA, with an overall power consumption of 200 μA from a 1.8 V supply. This balance between output swing, biasing conditions, and power efficiency ensures compatibility with subsequent signal processing stages, while supporting the stringent requirements of high-frequency radar front-ends.


.. image:: /_static/VCO_6G_active_load.png
   :alt: VCO schematic with active load
   :align: center
   :width: 70%