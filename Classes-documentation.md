The program adopts the Object Oriented Programming (OOP) paradigm. Below is the UML diagram of the main classes.

In UML class diagrams, abstract superclasses are represented using italic font and relationships such as generalization, composition, and dependency are indicated with distinct arrow types.
Generalization represents a hierarchical "is-a" relationship between a general abstract superclass (arrowhead end) and a specialized derived subclass (tail end).
Composition defines a strong "part-whole" relationship in which one class, the part (tail end), is owned by and cannot exist independently of another class, the whole (arrowhead end annotated with multiplicity, where * indicates an indefinite number of part instances).
Dependency represents a weaker "client-supplier" relationship in which one class, the client (tail end), uses or depends on another class, the supplier (arrowhead end), but does not own or contain it.

## Model classes
<p align="center">
<img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/diagrams/uml_class_model_transp.png" width="750" />
</p>

### Model classes
[Model](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Model.html)
- [Model_M](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Model_M.html)
- [Model_H](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Model_H.html)
- [Model_HM](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Model_HM.html)
- [Model H2](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Model_H2.html)
  - [Model_H2_PcPg](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Model_H2_PcPg.html)
- [Model_H2M](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Model_H2M.html)

### RegularElement classes
[RegularElement](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/RegularElement.html)
- [RegularElement_M](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/RegularElement_M.html)
- [RegularElement_H](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/RegularElement_H.html)
- [RegularElement_HM](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/RegularElement_HM.html)
- [RegularElement_H2](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/RegularElement_H2.html)
- [RegularElement_H2M](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/RegularElement_H2M.html)


### EnrichedElement classes
- [EnrichedElement_M](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/EnrichedElement_M.html)
- [EnrichedElement_H](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/EnrichedElement_H.html)


### DiscontinuityElement classes
[DiscontinuityElement](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/DiscontinuityElement.html)
  - [DiscontinuityElement_M](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/DiscontinuityElement_M.html)
  - [DiscontinuityElement_H](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/DiscontinuityElement_H.html)


### Shape classes
[Shape](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Shape.html)
  - [Shape_CST](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Shape_CST.html)
  - [Shape_LST](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Shape_LST.html)
  - [Shape_ISOQ4](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Shape_ISOQ4.html)
  - [Shape_ISOQ8](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Shape_ISOQ8.html)

### Material classes
- [Material_M](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Material_M.html)
- [Material_H](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Material_H.html)
- [Material_HM](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Material_HM.html)
- [Material H2](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Material_H2.html)
- [Material_H2M](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Material_H2M.html)

### MaterialDiscontinuity classes
- [MaterialDiscontinuity_M](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/MaterialDiscontinuity_M.html)
- [MaterialDiscontinuity_H](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/MaterialDiscontinuity_H.html)


## Material classes
<p align="center">
<img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/diagrams/uml_class_material_transp.png" width="750" />
</p>

### Material type classes
- [PorousMedia](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/PorousMedia.html)
- [Fluid](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Fluid.html)
  - [IdealGas](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/IdealGas.html)

### Mechanical law classes
[MechanicalLaw](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/MechanicalLaw.html)
  - [MechanicalLinearElastic](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/MechanicalLinearElastic.html)
  - [MechanicalElastoPlastic](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/MechanicalElastoPlastic.html)
    - [MechanicalElastoPlasticVonMises](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/MechanicalElastoPlasticVonMises.html)
    - [MechanicalElastoPlasticDruckerPrager](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/MechanicalElastoPlasticDruckerPrager.html)
  - [MechanicalIsotropicDamage](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/MechanicalIsotropicDamage.html)

### RelativePermeability
[RelativePermeability](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/RelativePermeability.html)
  - [RelativePermeabilityBrooksCoreyGas](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/RelativePermeabilityBrooksCoreyGas.html)
  - [RelativePermeabilityBrooksCoreyLiquid](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/RelativePermeabilityBrooksCoreyLiquid.html)
  - [RelativePermeabilityPolynomialGas](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/RelativePermeabilityPolynomialGas.html)
  - [RelativePermeabilityPolynomialLiquid](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/RelativePermeabilityPolynomialLiquid.html)
  - [RelativePermeabilityUMAT](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/RelativePermeabilityUMAT.html)
  - [RelativePermeabilityLiakopoulos](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/RelativePermeabilityLiakopoulosLiquid.html)

### CapillaryPressure
[CapillaryPressure](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/CapillaryPressure.html)
  - [CapillaryPressureBrooksCorey](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/CapillaryPressureBrooksCorey.html)
  - [CapillaryPressureUMAT](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/CapillaryPressureUMAT.html)
  - [CapillaryPressureLiakopoulos](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/CapillaryPressureLiakopoulos.html)


## Analysis classes
<p align="center">
<img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/diagrams/uml_class_anl_transp.png" width="750" />
</p>

### Analysis classes
  - [ResultAnalysis](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Result.html)
  - [Anl_Linear](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Anl_Linear.html)
  - [Anl_Nonlinear](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Anl_Nonlinear.html)
  - [Anl_Transient](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Anl_Transient.html)
    - [NonlinearScheme](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Anl_NonlinearQuasiStatic.html)
    - [NonlinearScheme_Newton](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/NonlinearScheme_Newton.html)
    - [NonlinearScheme_Picard](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/NonlinearScheme_Picard.html)




