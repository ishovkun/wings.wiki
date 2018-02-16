## Fluid behavior in the subsurface and on the surface
<img src="https://github.com/ishovkun/wings/wiki/images/wings-multiphase-schematics.png" width="800">

The diagram above demonstrates the behavior of gas, oil, and water components in in-situ conditions above and below the bubble point as well is on the surface (standard conditions). 
We assume that above the bubble point gas, oil, and water components are distributed in only liquid (oil and water) phases (left column in the figure). When the reservoir pressure falls below the bubble point, gas may come out of either liquid phase*. 
Rigorously speaking, during the transition across the bubble point, some amount of the gas component is transferred into the gaseous phase from both water and oleic phases. No transfer from the oleic phase to water phase or vice versa is allowed. 
Below the bubble point, all three phases are present in the reservoir. At the same time, the constitutes of these phases is not the same under the reservoir and surface conditions. **Wings** Blackoil formulation assumes that upon a transfer to the surface, gas can comes out of all three phases. No other component is released from other phases: water does not come out of the oleic or gaseous phases and oil is not released from water and gas either.

The coefficients that relate the amounts of a phase under reservoir conditions to surface conditions are as follows: \
B<sub>w</sub> is the ratio of the volume of the water phase under reservoir conditions to the volume of water produced at the surface, \
B<sub>o</sub> is the ratio of the volume of the oleic phase under reservoir conditions to the volume of oil  produced at the surface, \
B<sub>g</sub> is the ratio of the volume of the gaseous phase under reservoir conditions to the volume of gas produced at the surface.

The coefficients characterizing the amount of dissolved gas are as follows: \
R<sub>go</sub> (aka R<sub>s</sub>) is the amount of gas dissolved in the oleic phase in reservoir conditions.
R<sub>gw</sub> is the amount of gas dissolved in the water phase (I guess at some point I will allow this quantity to be non-zero only in the CO2 applications).

*Note that Blackoil models usually consider gas only dissolved in oil. Since Wings also aims model to CO<sub>2</sub> sequestration applications, we allow gas to be dissolved in the water phase as well.  

## Mass balance
Water Equation

![equation](http://latex.codecogs.com/gif.latex?%5Cfrac%7B%5Cphi%7D%7BB_w%7D%20%5Cfrac%7B%5Cpartial%20S_w%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cfrac%7BS_w%7D%7BB_w%5E0%7D%20%5Cleft%28%5Cfrac%7B1%7D%7BN%7D%20&plus;%20%5Cphi%5E0%20C_w%20%5Cright%29%20%5Cfrac%7B%5Cpartial%20p%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cfrac%7BS_w%20%5Calpha%7D%7BB_w%5E0%7D%20%5Cfrac%7B%5Cpartial%20%5Cvarepsilon_v%7D%7B%5Cpartial%20t%7D%20%3D%20-%5Cnabla%20%5Ccdot%20%5Cleft%5B%20%5Cfrac%7Bk%20k_w%7D%7BB_w%20%5Cmu_w%7D%20%5Cleft%28%20%5Cnabla%20p_w%20-%20%5Crho_w%20%5Cbold%7Bg%7D%20%5Cright%29%20%5Cright%5D)

Oil Equation

![equation](http://latex.codecogs.com/gif.latex?%5Cfrac%7B%5Cphi%7D%7BB_o%7D%20%5Cfrac%7B%5Cpartial%20S_w%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cfrac%7BS_w%7D%7BB_o%5E0%7D%20%5Cleft%28%5Cfrac%7B1%7D%7BN%7D%20&plus;%20%5Cphi%5E0%20C_o%20%5Cright%29%20%5Cfrac%7B%5Cpartial%20p%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cfrac%7BS_o%20%5Calpha%7D%7BB_o%5E0%7D%20%5Cfrac%7B%5Cpartial%20%5Cvarepsilon_v%7D%7B%5Cpartial%20t%7D%20%3D%20-%5Cnabla%20%5Ccdot%20%5Cleft%5B%20%5Cfrac%7Bk%20k_o%7D%7BB_o%20%5Cmu_o%7D%20%5Cleft%28%20%5Cnabla%20p_o%20-%20%5Crho_o%20%5Cbold%7Bg%7D%20%5Cright%29%20%5Cright%5D)

Gas equation

![equation](http://latex.codecogs.com/gif.latex?%5Cbegin%7Baligned%7D%20%5Cphi%20%5Cleft%28%20%5Cfrac%7B1%7D%7BB_g%7D%20%5Cfrac%7B%5Cpartial%20S_g%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cfrac%7BR_%7Bgo%7D%5Eo%7D%7BB_o%7D%20%5Cfrac%7B%5Cpartial%20S_o%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cfrac%7BR_%7Bgw%7D%5Ew%7D%7BB_g%7D%20%5Cfrac%7B%5Cpartial%20S_g%7D%7B%5Cpartial%20t%7D%20%5Cright%29%20&plus;%20%5Cleft%5B%20%5Cleft%28%20%5Cfrac%7BS_g%7D%7BB_g%7D%20&plus;%20%5Cfrac%7BS_o%20R_%7Bgo%7D%5Eo%7D%7BB_o%7D%20&plus;%20%5Cfrac%7BS_w%20R_%7Bgw%7D%5Ew%7D%7BB_g%7D%20%5Cright%29%20%5Cfrac%7B1%7D%7BN%7D%20&plus;%20%5Cphi%20%5Cleft%28%20S_g%20c_g%20&plus;%20S_o%20R_%7Bgo%7D%5Eo%20c_o%20&plus;%20S_w%20R_%7Bgw%7D%5Ew%20c_w%20&plus;%20%5Cfrac%7BS_o%7D%7BB_o%7D%20R_%7Bgo%7D%5E%7Bo%20%27%7D%20&plus;%20%5Cfrac%7BS_w%7D%7BB_w%7D%20R_%7Bgw%7D%5E%7Bw%20%27%7D%20%5Cright%29%20%5Cright%5D%20%5Cfrac%7B%5Cpartial%20p%7D%7B%5Cpartial%20t%7D%20&plus;%20%5C%5C%20%5Cleft%28%20%5Cfrac%7Bc_g%7D%7BB_g%7D%20&plus;%20%5Cfrac%7BS_o%20R_%7Bgo%7D%5Eo%7D%7BB_o%7D%20&plus;%20%5Cfrac%7BS_w%20R_%7Bgw%7D%5Ew%7D%7BB_w%7D%20%5Cright%29%20%5Calpha%20%5Cfrac%7B%5Cpartial%20%5Cvarepsilon_v%7D%7B%5Cpartial%20t%7D%20%3D%20-%5Cnabla%20%5Ccdot%20%5Cleft%5B%20%5Cfrac%7Bk%20k_g%7D%7BB_g%20%5Cmu_g%7D%20%5Cleft%28%20%5Cnabla%20p_g%20-%20%5Crho_g%20%5Cbold%7Bg%7D%20%5Cright%29%20&plus;%20R_%7Bgo%7D%5Eo%20%5Cfrac%7Bk%20k_o%7D%7BB_o%20%5Cmu_o%7D%20%5Cleft%28%20%5Cnabla%20p_o%20-%20%5Crho_o%20%5Cbold%7Bg%7D%20%5Cright%29%20&plus;%20R_%7Bgw%7D%5Ew%20%5Cfrac%7Bk%20k_w%7D%7BB_w%20%5Cmu_w%7D%20%5Cleft%28%20%5Cnabla%20p_w%20-%20%5Crho_w%20%5Cbold%7Bg%7D%20%5Cright%29%20%5Cright%5D%20%5Cend%7Baligned%7D)

## Discretization with Finite Volumes
Water:

![equation](http://latex.codecogs.com/gif.latex?C_%7B1w%7D%20%5Cfrac%7B%5Cpartial%20S_w%7D%7B%5Cpartial%20t%7D%20&plus;%20C_%7B1p%7D%20%5Cfrac%7B%5Cpartial%20p%7D%7B%5Cpartial%20t%7D%20&plus;%20C_%7B1%5Cepsilon%7D%20%5Cfrac%7B%5Cpartial%20%5Cvarepsilon_V%7D%7B%5Cpartial%20t%7D%20%3D%20%5Csum_f%20T_w%5Ef%20%5CDelta%20p_f%20-%20%5Csum_f%20G_w%5Ef%20&plus;%20Q_w)


Oil:

![equation](http://latex.codecogs.com/gif.latex?C_%7B2o%7D%20%5Cfrac%7B%5Cpartial%20S_o%7D%7B%5Cpartial%20t%7D%20&plus;%20C_%7B2p%7D%20%5Cfrac%7B%5Cpartial%20p%7D%7B%5Cpartial%20t%7D%20&plus;%20C_%7B2%5Cepsilon%7D%20%5Cfrac%7B%5Cpartial%20%5Cvarepsilon_V%7D%7B%5Cpartial%20t%7D%20%3D%20%5Csum_f%20T_o%5Ef%20%5CDelta%20p_o%5Ef%20-%20%5Csum_f%20G_o%5Ef%20&plus;%20Q_o)


Gas:

![equation](http://latex.codecogs.com/gif.latex?C_%7B3g%7D%20%5Cfrac%7B%5Cpartial%20S_g%7D%7B%5Cpartial%20t%7D%20&plus;%20C_%7B3o%7D%20%5Cfrac%7B%5Cpartial%20S_o%7D%7B%5Cpartial%20t%7D%20&plus;%20C_%7B3w%7D%20%5Cfrac%7B%5Cpartial%20S_w%7D%7B%5Cpartial%20t%7D%20&plus;%20C_%7B3p%7D%20%5Cfrac%7B%5Cpartial%20p%7D%7B%5Cpartial%20t%7D%20&plus;%20C_%7B3%5Cepsilon%7D%20%5Cfrac%7B%5Cpartial%20%5Cvarepsilon_V%7D%7B%5Cpartial%20t%7D%20%3D%20%5C%5C%20%5Csum_f%20%5Cleft%28%20T_g%5Ef%20%5CDelta%20p_g%5Ef%20&plus;%20R_%7Bgo%7D%5E%7Bo%20f%7D%20T_o%5Ef%20%5CDelta%20p_o%5Ef%20&plus;%20R_%7Bgw%7D%5E%7Bw%20f%7D%20T_w%5Ef%20%5CDelta%20p_w%5Ef%20-%20G_g%5Ef%20-%20R_%7Bgo%7D%5E%7Bo%20f%7D%20G_o%5Ef%20-%20R_%7Bgw%7D%5E%7Bw%20f%7D%20G_w%5Ef%20%5Cright%29%20&plus;%20Q_g)

## Coefficients:
![equation](http://latex.codecogs.com/gif.latex?%5Cbegin%7Baligned%7D%20%26%20C_%7B1w%7D%20%3D%20%5Cfrac%7B%5Cphi%7D%7BB_w%7D%20%5CDelta%20V%20%5Cquad%20%26C_%7B1p%7D%20%26%3D%20%5Cfrac%7BS_w%7D%7BB_w%7D%20%5Cleft%28%20%5Cfrac%7B1%7D%7BN%7D%20&plus;%20%5Cphi%5E0%20c_w%20%5Cright%29%20%5CDelta%20V%20%5Cquad%20%26%20C_%7B1%5Cepsilon%7D%20%3D%20%5Cfrac%7BS_w%7D%7BB_w%5E0%7D%20%5Calpha%20%5CDelta%20V%20%5C%5C%20%26%20C_%7B2o%7D%20%3D%20%5Cfrac%7B%5Cphi%7D%7BB_o%7D%20%5CDelta%20V%20%5Cquad%20%26C_%7B2p%7D%20%26%3D%20S_o%5Cleft%28%5Cfrac%7B1%7D%7BB_o%20N%7D%20&plus;%20%5Cphi%5E0%20c_o%20%5Cright%29%20%5CDelta%20V%20%26%20%5Cquad%20C_%7B2%5Cepsilon%7D%20%3D%20%5Cfrac%7BS_o%7D%7BB_o%5E0%7D%20%5Calpha%20%5CDelta%20V%20%5C%5C%20%26%20C_%7B3g%7D%20%3D%20%5Cfrac%7B%5Cphi%7D%7BB_g%7D%20%5CDelta%20V%20%5Cquad%20%26C_%7B3o%7D%20%26%3D%20%5Cfrac%7BR_%7Bgo%7D%5Eo%20%5Cphi%7D%20%7BB_o%7D%20%5CDelta%20V%20%26%20%5Cquad%20C_%7B3w%7D%20%3D%20%5Cfrac%7BR_%7Bgw%7D%5Ew%20%5Cphi%7D%20%7BB_w%7D%20%5CDelta%20V%20%26%20%5Cquad%20C_%7B3%5Cepsilon%7D%20%3D%20%5Cfrac%7BS_g%7D%7BB_g%5E0%7D%20%5Calpha%20%5CDelta%20V%20%5C%5C%20%5Cend%7Baligned%7D)

![equation](http://latex.codecogs.com/gif.latex?%5Cbegin%7Baligned%7D%20C_%7B3p%7D%20%3D%20%5Cleft%28%20%5Cfrac%7BS_g%7D%7BB_g%7D%20&plus;%20%5Cfrac%7BS_o%20R_%7Bgo%7D%5Eo%7D%7BB_o%7D%20&plus;%20%5Cfrac%7BS_w%20R_%7Bgw%7D%5Ew%7D%7BB_g%7D%20%5Cright%29%20%5Cfrac%7B1%7D%7BN%7D%20&plus;%20%5Cphi%20%5Cleft%28%20S_g%20c_g%20&plus;%20S_o%20R_%7Bgo%7D%5Eo%20c_o%20&plus;%20S_w%20R_%7Bgw%7D%5Ew%20c_w%20&plus;%20%5Cfrac%7BS_o%7D%7BB_o%7D%20R_%7Bgo%7D%5E%7Bo%20%27%7D%20&plus;%20%5Cfrac%7BS_w%7D%7BB_w%7D%20R_%7Bgw%7D%5E%7Bw%20%27%7D%20%5Cright%29%20%5Cend%7Baligned%7D)
![equation](http://latex.codecogs.com/gif.latex?%5Cbegin%7Baligned%7D%20%26T_w%5Ef%20%3D%20%5Cleft%28%20%5Cfrac%7Bk%20k_%7Brw%7D%7D%7BB_w%20%5Cmu_w%7D%20%5Cright%29%5Ef%20%5Cnabla%20%5Ccdot%20%5Cbold%7Bn_f%7D%20%5CDelta%20A_f%20%5Cquad%20%26T_o%5Ef%20%3D%20%5Cleft%28%20%5Cfrac%7Bk%20k_%7Bro%7D%7D%7BB_o%20%5Cmu_o%7D%20%5Cright%29%5Ef%20%5Cnabla%20%5Ccdot%20%5Cbold%7Bn_f%7D%20%5CDelta%20A_f%20%5Cquad%20%26T_g%5Ef%20%3D%20%5Cleft%28%20%5Cfrac%7Bk%20k_%7Brg%7D%7D%7BB_g%20%5Cmu_g%7D%20%5Cright%29%5Ef%20%5Cnabla%20%5Ccdot%20%5Cbold%7Bn_f%7D%20%5CDelta%20A_f%20%5C%5C%20%26G_w%5Ef%20%3D%20%5Cleft%28%20%5Cfrac%7Bk_z%20k_%7Brw%7D%20%5Crho_w%7D%7BB_w%20%5Cmu_w%20%5CDelta%20z%7D%20%5Cright%29%5Ef%20%5Cbold%7Bg%7D%20%5Ccdot%20%5Cbold%7Bn_f%7D%20%5CDelta%20A_f%20%5Cquad%20%26G_o%5Ef%20%3D%20%5Cleft%28%20%5Cfrac%7Bk_z%20k_%7Bro%7D%20%5Crho_o%7D%7BB_o%20%5Cmu_o%20%5CDelta%20z%7D%20%5Cright%29%5Ef%20%5Cbold%7Bg%7D%20%5Ccdot%20%5Cbold%7Bn_f%7D%20%5CDelta%20A_f%20%5Cquad%20%26G_g%5Ef%20%3D%20%5Cleft%28%20%5Cfrac%7Bk_z%20k_%7Brg%7D%20%5Crho_g%7D%7BB_g%20%5Cmu_g%20%5CDelta%20z%7D%20%5Cright%29%5Ef%20%5Cbold%7Bg%7D%20%5Ccdot%20%5Cbold%7Bn_f%7D%20%5CDelta%20A_f%20%5C%5C%20%5Cend%7Baligned%7D)
![equation](http://latex.codecogs.com/gif.latex?%5Cbegin%7Baligned%7D%20%26%20Q_w%20%3D%20%5Cfrac%7B%5Ctilde%7Bm%7D_w%7D%7B%5Crho_w%5E%7Bsc%7D%7D%20%5Cquad%20%26Q_o%20%3D%20%5Cfrac%7B%5Ctilde%7Bm%7D_o%7D%7B%5Crho_o%5E%7Bsc%7D%7D%20%5Cend%7Baligned%7D)

![equation](http://latex.codecogs.com/gif.latex?%5Cbegin%7Baligned%7D%20Q_g%20%3D%20%5Cfrac%7B%5Ctilde%7Bm%7D_g%7D%7B%5Crho_g%5E%7Bsc%7D%7D%20&plus;%20%5Cbegin%7Bcases%7D%200%20%26%5Ctext%7Bif%20injector%7D%20%5C%5C%20%5Cfrac%7BR_%7Bgo%7D%5Eo%20%5Ctilde%7Bm%7D_o%20&plus;%20R_%7Bgw%7D%5Ew%20%5Ctilde%7Bm%7D_w%7D%7B%5Crho_g%5E%7Bsc%7D%7D%20%26%5Ctext%7Bif%20producer%7D%20%5Cend%7Bcases%7D%20%5Cend%7Baligned%7D)

## Basic notation
ϕ is porosity, \
k is absolute permeability, \
S<sub>w</sub>, S<sub>o</sub>, and S<sub>g</sub> are water, oil, and gas saturations, respectively, \
μ<sub>w</sub>, μ<sub>o</sub>, and μ<sub>g</sub> are water, oil, and gas viscosities, respectively, \
α is the Biot coefficient, \
c<sub>w</sub>, c<sub>o</sub>, c<sub>g</sub>, and c<sub>r</sub> are water, oil, gas, and rock compressibilities, respectively, \
Δ z is the altitude difference between two cells.