The object of the class **MaterialTwoPhaseFlow** is composed by:
* **liqRelativePermeability**: object of the class relativePermeability to compute the liquid phase relative permeability
* **gasRelativePermeability**: object of the class relativePermeability to compute the gas phase relative permeability
* **capillaryPressure**: object of the class capillaryPressure to evaluate the saturation law
* **liquidFluid**: object of the class Fluid that stores and computes the properties of the liquid phase fluid
* **gasFluid**: object of the class Fluid that stores and computes the properties of the gas phase fluid
* **porousMedia**: object of the class porousMedia that stores and computes the properties of the porous media

**Relative permeability**

$\mathbf{k} = \frac{k_{r\pi}}{\mu_{\pi}}\mathbf{K}$
