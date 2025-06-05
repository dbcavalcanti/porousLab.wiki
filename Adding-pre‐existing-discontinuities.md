# 🧩 How to Add Discontinuities to a Model in PorousLab

Discontinuities (e.g., fractures or faults) are represented with the `Discontinuity` class in PorousLab. These can be manually defined or imported from external files. After creation, they are added to the model using the `addPreExistingDiscontinuities()` method.

---

## 🔧 1. Manual Definition (Polyline)

Use this approach for simple, idealized fracture geometries.

```matlab
% Define fracture geometry as a polyline
Dx = [0.00; 2.00];
Dy = [0.25; 1.75];
fracture = Discontinuity([Dx, Dy], true);  % 'true' indicates strong discontinuity

% Set fracture properties (required for mechanical models)
fracture.cohesiveLaw     = 'elastic';
fracture.initialAperture = 0.0;
fracture.shearStiffness  = 1.0;
fracture.normalStiffness = 1.0;

% Optional: configure enrichment modes
discontinuityData = struct('addStretchingMode', false, 'addRelRotationMode', true);

% Add to model
mdl.addPreExistingDiscontinuities(fracture, discontinuityData);
```

> 💡 Use `fracture.plotIntersectedGeometry()` to visualize the intersected mesh.

---

## 📂 2. Import From External File (`.mat`)

This is the recommended approach for realistic models with multiple discontinuities.

```matlab
% Load a cell array of polylines from external file
load('FractureDataReservoirCell.mat');  % e.g., {{[x1,y1; x2,y2]}, {[x3,y3; x4,y4]}, ...}

% Create array of Discontinuity objects
nd = length(FractureDataReservoirCell);
fractures(1,nd) = Discontinuity();  % Preallocate array

for i = 1:nd
    fractures(i) = Discontinuity(FractureDataReservoirCell{i}, true);
    fractures(i).fluid = water;             % Only for hydraulic models
    fractures(i).initialAperture = 1e-3;
end

% Add all fractures to the model
mdl.addPreExistingDiscontinuities(fractures);
```

---

## 🧪 Notes

- ✅ For **mechanical models (`Model_M`)**, define:
  - `cohesiveLaw`, `normalStiffness`, and `shearStiffness`
- ✅ For **hydraulic models (`Model_H`)**, define:
  - `fluid` and `initialAperture`
- 🔁 You can control enrichment using:
  ```matlab
  discontinuityData = struct('addStretchingMode', true, 'addRelRotationMode', false);
  ```

---

## 📊 Visualization

After running the simulation, visualize the geometry intersected by the discontinuity using:

```matlab
fracture.plotIntersectedGeometry();
```

Or for multiple fractures:

```matlab
for i = 1:length(mdl.discontinuitySet)
    mdl.discontinuitySet(i).plotIntersectedGeometry();
end
```
