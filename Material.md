The object of the class **MaterialTwoPhaseFlow** is composed by:
* **liqRelativePermeability**: object of the class relativePermeability to compute the liquid phase relative permeability
* **gasRelativePermeability**: object of the class relativePermeability to compute the gas phase relative permeability
* **capillaryPressure**: object of the class capillaryPressure to evaluate the saturation law
* **liquidFluid**: object of the class Fluid that stores and computes the properties of the liquid phase fluid
* **gasFluid**: object of the class Fluid that stores and computes the properties of the gas phase fluid
* **porousMedia**: object of the class porousMedia that stores and computes the properties of the porous media

### **Material Models**

#### **Saturation Law**
- Brooks and Corey
- User-defined law (UMAT)
- Liakopoulos

#### **Liquid Relative Permeability**
- Brooks and Corey
- User-defined law (UMAT)
- Liakopoulos
- Polynomial

#### **Gas Relative Permeability**
- Brooks and Corey
- User-defined law (UMAT)
- Polynomial


