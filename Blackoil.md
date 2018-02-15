# Wings Multiphase
![f1]

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=m=\frac{m_0}{\sqrt{1-{\frac{v^2}{c^2}}}}
Water Equation
$$$
\frac{\phi}{B_w} \frac{\partial S_w}{\partial t} +
\frac{S_w}{B_w^0} \left(\frac{1}{N} + \phi^0 C_w  \right) \frac{\partial p}{\partial t} +
\frac{S_w \alpha}{B_w^0} \frac{\partial \varepsilon_v}{\partial t} 
=
-\nabla \cdot \left[ \frac{k k_w}{B_w \mu_w} \left( \nabla p_w - \rho_w \bold{g}  \right)  \right]
$$$
Oil Equation
$$$
\frac{\phi}{B_o} \frac{\partial S_w}{\partial t} +
\frac{S_w}{B_o^0} \left(\frac{1}{N} + \phi^0 C_o  \right) \frac{\partial p}{\partial t} +
\frac{S_o \alpha}{B_o^0} \frac{\partial \varepsilon_v}{\partial t} 
=
-\nabla \cdot \left[ \frac{k k_o}{B_o \mu_o} \left( \nabla p_o - \rho_o \bold{g}  \right)  \right]
$$$
Gas equation
$$$
\begin{aligned}
\phi \left( \frac{1}{B_g} \frac{\partial S_g}{\partial t} +
\frac{R_{go}^o}{B_o} \frac{\partial S_o}{\partial t} +
\frac{R_{gw}^w}{B_g} \frac{\partial S_g}{\partial t}
\right)
+ \left[
\left( 
\frac{S_g}{B_g} +
\frac{S_o R_{go}^o}{B_o} +
\frac{S_w R_{gw}^w}{B_g}
\right) \frac{1}{N}
+
\phi \left(
S_g c_g + S_o R_{go}^o c_o + 
S_w R_{gw}^w c_w + 
\frac{S_o}{B_o} R_{go}^{o '} + 
\frac{S_w}{B_w} R_{gw}^{w '}
\right)
\right] \frac{\partial p}{\partial t} 
+  \\
\left( \frac{c_g}{B_g} + \frac{S_o R_{go}^o}{B_o} + \frac{S_w R_{gw}^w}{B_w}  \right) \alpha \frac{\partial \varepsilon_v}{\partial t} 
=
-\nabla \cdot \left[
\frac{k k_g}{B_g \mu_g} \left( \nabla p_g - \rho_g \bold{g}  \right)  +
R_{go}^o \frac{k k_o}{B_o \mu_o} \left( \nabla p_o - \rho_o \bold{g}  \right)  +
R_{gw}^w \frac{k k_w}{B_w \mu_w} \left( \nabla p_w - \rho_w \bold{g}  \right)
\right]
\end{aligned}
$$$

Multiply Each equation by cell volume and apply notation.
Water:
$$$
C_{1w} \frac{\partial S_w}{\partial t} +  C_{1p} \frac{\partial p}{\partial t} + 
C_{1\epsilon} \frac{\partial \varepsilon_V}{\partial t} = \sum_f T_w^f \Delta p_f - \sum_f G_w^f + Q_w
$$$

Oil:
$$$
C_{2o} \frac{\partial S_o}{\partial t} +  C_{2p} \frac{\partial p}{\partial t} + 
C_{2\epsilon} \frac{\partial \varepsilon_V}{\partial t} = \sum_f T_o^f \Delta p_o^f - \sum_f G_o^f + Q_o
$$$

Gas:
$$$
C_{3g} \frac{\partial S_g}{\partial t} + C_{3o} \frac{\partial S_o}{\partial t} + C_{3w} \frac{\partial S_w}{\partial t} +
C_{3p} \frac{\partial p}{\partial t} +  C_{3\epsilon} \frac{\partial \varepsilon_V}{\partial t} =
\sum_f \left( 
T_g^f \Delta p_g^f +  R_{go}^{o f} T_o^f \Delta p_o^f  + R_{gw}^{w f} T_w^f \Delta p_w^f 
- G_g^f - R_{go}^{o f} G_o^f - R_{gw}^{w f} G_w^f
\right)
 + Q_g
$$$
Coefficients:
$$$
\begin{aligned}
& C_{1w} = \frac{\phi}{B_w} \Delta V \quad &C_{1p} &= \frac{S_w}{B_w} \left( \frac{1}{N} + \phi^0 c_w \right) \Delta V 
\quad & C_{1\epsilon} = \frac{S_w}{B_w^0} \alpha \Delta V  \\
& C_{2o} = \frac{\phi}{B_o} \Delta V \quad &C_{2p} &= S_o\left(\frac{1}{B_o N} + \phi^0 c_o \right) \Delta V 
\quad & C_{2\epsilon} = \frac{S_o}{B_o^0} \alpha \Delta V  \\
& C_{3g} = \frac{\phi}{B_g} \Delta V \quad &C_{3o} &= \frac{R_{go}^o \phi} {B_o} \Delta V 
&C_{3w} &= \frac{R_{gw}^w \phi} {B_w} \Delta V
\quad &C_{3\epsilon} = \frac{S_o}{B_o^0} \alpha \Delta V  \\
\end{aligned}
$$$

$$$
\begin{aligned}
C_{3p} = 
\left( 
\frac{S_g}{B_g} +
\frac{S_o R_{go}^o}{B_o} +
\frac{S_w R_{gw}^w}{B_g}
\right) \frac{1}{N}
+
\phi \left(
S_g c_g + S_o R_{go}^o c_o + 
S_w R_{gw}^w c_w + 
\frac{S_o}{B_o} R_{go}^{o '} + 
\frac{S_w}{B_w} R_{gw}^{w '}
\right)
& C_{3\epsilon} = \frac{S_o}{B_o^0} \alpha \Delta V  \\
\end{aligned}
$$$
$$$
\begin{aligned}
&T_w^f = \left( \frac{k k_{rw}}{B_w \mu_w} \right)^f \nabla \cdot \bold{n_f} \Delta A_f
\quad &T_o^f = \left( \frac{k k_{ro}}{B_o \mu_o} \right)^f \nabla \cdot \bold{n_f} \Delta A_f
\quad &T_g^f = \left( \frac{k k_{rg}}{B_g \mu_g} \right)^f \nabla \cdot \bold{n_f} \Delta A_f \\
&G_w^f = \left( \frac{k_z k_{rw} \rho_w}{B_w \mu_w \Delta z} \right)^f \bold{g} \cdot \bold{n_f} \Delta A_f
\quad &G_o^f = \left( \frac{k_z k_{ro} \rho_o}{B_o \mu_o \Delta z} \right)^f \bold{g} \cdot \bold{n_f} \Delta A_f
\quad &G_g^f = \left( \frac{k_z k_{rg} \rho_g}{B_g \mu_g \Delta z} \right)^f \bold{g} \cdot \bold{n_f} \Delta A_f \\
\end{aligned}
$$$
$$$
\begin{aligned}
& Q_w = \frac{\tilde{m}_w}{\rho_w^{sc}}
\quad &Q_o = \frac{\tilde{m}_o}{\rho_o^{sc}}
\end{aligned}
$$$
$$$
\begin{aligned}
Q_g = \frac{\tilde{m}_g}{\rho_g^{sc}} + \begin{cases}
0  &\text{if injector} \\
\frac{R_{go}^o \tilde{m}_o + R_{gw}^w \tilde{m}_w}{\rho_g^{sc}} &\text{if producer}
\end{cases}
\end{aligned}
$$$
