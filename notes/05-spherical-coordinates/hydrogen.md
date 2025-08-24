### Hamilton 量

设质量为 $\mu $的粒子在 球对称中心势 $V( r)$中运动，则 Hamilton 量可表示为

$H=\frac{\boldsymbol{p}^{2}}{2\mu } +V( r) =-\frac{\hbar ^{2}}{2\mu }\boldsymbol{\nabla }^{2} +V( r)$

其中 $r$ 是标量。

### 球坐标能量本征方程

用球坐标表示微分

$\boldsymbol{p}^{2} =-\hbar ^{2}\boldsymbol{\nabla }^{2} =-\frac{\hbar ^{2}}{r^{2}}\frac{\partial }{\partial r} r^{2}\frac{\partial }{\partial r} +\frac{\boldsymbol{l}^{2}}{r^{2}} =-\frac{\hbar ^{2}}{r}\left( r\frac{\partial ^{2}}{\partial r^{2}} +2\frac{\partial }{\partial r}\right) +\frac{\boldsymbol{l}^{2}}{r^{2}} =-\frac{\hbar ^{2}}{r}\frac{\partial ^{2}}{\partial r^{2}} r+\frac{\boldsymbol{l}^{2}}{r^{2}}$

那么能量本征方程可以表示为

$\left[ -\frac{\hbar ^{2}}{2\mu r}\frac{\partial ^{2}}{\partial r^{2}} r+\frac{\boldsymbol{l}^{2}}{2\mu r^{2}} +V( r)\right] \psi =E\psi $

其中，左边第一项称为径向动能算符，第二项称为离心势能(centrifugal potential)

### 待定系数法

假设存在极坐标解

$\psi ( r,\theta ,\varphi ) =R_{l}( r) Y_{lm}( \theta ,\varphi ) ,\ l=0,1,2,...\ ,\ m=-l,-l+1,...,l$

代入能量本征方程

$\frac{d^{2}}{dr^{2}} R_{l}( r) Y_{lm}( \theta ,\varphi ) +\frac{2}{r}\frac{d}{dr} R_{l}( r) Y_{lm}( \theta ,\varphi ) -\frac{\boldsymbol{l}^{2}}{r^{2}} R_{l}( r) Y_{lm}( \theta ,\varphi ) +\frac{2\mu }{\hbar ^{2}}( E-V( r)) R_{l}( r) Y_{lm}( \theta ,\varphi ) =0$

其中

$\frac{\boldsymbol{l}^{2}}{r^{2}} R_{l}( r) Y_{lm}( \theta ,\varphi ) =\frac{\hbar^{2} l( l+1)}{r^{2}} R_{l}( r) Y_{lm}( \theta ,\varphi )$

> 证明过程请参考 [angular-momentum-operator.md](angular-momentum-operator.md)

注意 $Y_{lm}( \theta ,\varphi )$ 可以左右约掉，那么得到径向波函数 $R_{l}( r)$ 的约束方程

$\frac{d^{2} R( r)}{dr^{2}} +\frac{2}{r}\frac{dR( r)}{dr} -\frac{l( l+1)}{r^{2}} R( r) +\frac{2\mu }{\hbar ^{2}}( E-V( r)) R( r) =0$

