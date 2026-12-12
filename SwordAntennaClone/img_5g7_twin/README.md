# 5G7 Twinblade 

Just a 180-degree rotated and combined copy. Hopefully it will give more gain.  

![photo](photo.png)  

![Twinblade_5G7_v1p1_simulated_rgain3d_5800](Twinblade_5G7_v1p1_simulated_rgain3d_5800.png)  

Note:  

1. There are 3 lines in those plots, which show a sweep of the FR-4 substrate's permittivity over a very conservative range of about +-2%.  
Yes, and... your measured zero will occur at any place in that S11 plot.  
FR-4 is not a standard; JLCPCB has multiple substrate suppliers, and they give different materials. So the permittivity will be different.  
And the temperature will affect it too. Some say it can be +-10% or more...(   

![S11](Twinblade_5G7_v1p1_simulated_s11.png)  

![S11_measured](Twinblade_5G7_v1p1_measured_S11_VSWR.png)  
 
As you've seen FR-4 is really not a good candidate. For better performance please just close this page and buy those with Rogers )  

2. The direction of maximum gain (phi=0deg, 6.5~7.1 dBi in the plot) is along the Z axis (same as the PCB thickness).  

![rpattern_phi0deg_90deg](Twinblade_5G7_v1p1_simulated_rpattern_phi0deg_90deg_5800Mhz.png)  

![rgain_vs_freq_theta0deg](Twinblade_5G7_v1p1_simulated_rgain_vs_freq_theta0deg.png)  

![rgain_vs_freq_theta90deg](Twinblade_5G7_v1p1_simulated_rgain_vs_freq_theta90deg.png)  


3. It's fed by an SMA connector. If you need to solder any coaxial cable directly to the antenna, please refer to what other commercial products have done.  

4. Again, there's another zero at ~6.6GHz, as shown in that measured plot; I've explained that in orig_5G2_notes why it has a bad radiation though the S11 seems good.  

![NOT_A_USABLE_ZERO](Twinblade_5G7_v1p1_simulated_rgain_6600_NOT_A_USABLE_ZERO.png)  

5. To protect your PA, please buy any VNA and choose a frequency with S11<-10dB (VSWR<2).  