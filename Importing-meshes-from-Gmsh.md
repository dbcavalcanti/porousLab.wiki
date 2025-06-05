To generate meshes that are not rectangular domains, you can use [Gmsh](https://gmsh.info/).

Here we provide a script using the Gmsh API in Python. It also requires: numpy and scipy.

Here, you can find the mesh for a [slope stability example](https://github.com/dbcavalcanti/porousLab/blob/main/benchmarks/M/Example_SlopeStability.m).

The script will generate two .mat arrays: NODE and ELEM. These should be loaded in the Matlab workspace, as it is done in the [example](https://github.com/dbcavalcanti/porousLab/blob/main/benchmarks/M/Example_SlopeStability.m) using this mesh.

```python
# ------------------------------------------------------------------------------
#
#  This script uses Gmsh to the mesh of a slope stability problem using quadratic
#  elements. The mesh is generated using transfinite meshing and the nodes are
#  renumbered using the Cuthill-McKee algorithm.
#  The mesh is then exported to a .mat file for use in PorousLab.
#
#  Author: Danilo Cavalcanti
#  December 2024
#
# ------------------------------------------------------------------------------

import numpy as np
import gmsh
import scipy.io

# ===  INITIALIZE GMSH ====================================================

gmsh.initialize()
gmsh.option.setNumber("General.Terminal", 1)

# ===  CREATING THE GEOMETRY ===============================================

# Domain dimensions (m)
dim = 2
Nel = 10

# Mesh characteristic lenght
lc = 10.0/Nel

# Points of the geometry
p1  = gmsh.model.geo.addPoint( 0.0,  0.0, 0.0)
p2  = gmsh.model.geo.addPoint(75.0,  0.0, 0.0)
p3  = gmsh.model.geo.addPoint(75.0, 30.0, 0.0)
p4  = gmsh.model.geo.addPoint(45.0, 30.0, 0.0)
p5  = gmsh.model.geo.addPoint(35.0, 40.0, 0.0)
p6  = gmsh.model.geo.addPoint( 0.0, 40.0, 0.0)

p7  = gmsh.model.geo.addPoint(20.0, 40.0, 0.0)
p8  = gmsh.model.geo.addPoint(20.0, 30.0, 0.0)
p9  = gmsh.model.geo.addPoint(20.0, 28.0, 0.0)
p10 = gmsh.model.geo.addPoint(45.0, 28.0, 0.0)
p11 = gmsh.model.geo.addPoint(0.0, 6.0, 0.0)

# Outer lines of the domain
l1 = gmsh.model.geo.addLine(p1, p2)
l2 = gmsh.model.geo.addLine(p2, p3)
l3 = gmsh.model.geo.addLine(p3, p4)
l4 = gmsh.model.geo.addLine(p4, p5)
l5 = gmsh.model.geo.addLine(p5, p7)
l6 = gmsh.model.geo.addLine(p7, p6)
l7 = gmsh.model.geo.addLine(p6, p11)
l15 = gmsh.model.geo.addLine(p11, p1)

# Internal lines of the domain
l8 = gmsh.model.geo.addLine(p7, p8)
l9 = gmsh.model.geo.addLine(p8, p9)
l10 = gmsh.model.geo.addLine(p9, p10)
l11 = gmsh.model.geo.addLine(p10, p4)
l12 = gmsh.model.geo.addLine(p4, p8)
l13 = gmsh.model.geo.addLine(p10, p2)
l14 = gmsh.model.geo.addLine(p9, p1)
l16 = gmsh.model.geo.addLine(p11, p8)

# Create closed curves
curv1 = gmsh.model.geo.addCurveLoop([l1, -l13, -l10, l14])
curv2 = gmsh.model.geo.addCurveLoop([l2, l3, -l11, l13])
curv3 = gmsh.model.geo.addCurveLoop([l4, l5, l8, -l12])
curv4 = gmsh.model.geo.addCurveLoop([l6, l7, l16, -l8])
curv5 = gmsh.model.geo.addCurveLoop([l15, -l14, -l9, -l16])
curv6 = gmsh.model.geo.addCurveLoop([l10, l11, l12, l9])

# Create the surface
surf1 = gmsh.model.geo.addPlaneSurface([curv1])
surf2 = gmsh.model.geo.addPlaneSurface([curv2])
surf3 = gmsh.model.geo.addPlaneSurface([curv3])
surf4 = gmsh.model.geo.addPlaneSurface([curv4])
surf5 = gmsh.model.geo.addPlaneSurface([curv5])
surf6 = gmsh.model.geo.addPlaneSurface([curv6])

# Combine the triangles to obtain quadrilateral elements
gmsh.model.geo.mesh.setRecombine(2, surf1)
gmsh.model.geo.mesh.setRecombine(2, surf2)
gmsh.model.geo.mesh.setRecombine(2, surf3)  
gmsh.model.geo.mesh.setRecombine(2, surf4)
gmsh.model.geo.mesh.setRecombine(2, surf5)
gmsh.model.geo.mesh.setRecombine(2, surf6)

# Synchronize the model
gmsh.model.geo.synchronize()

# ===  DEFINITION OF THE PHYSICAL GROUPS =====================================

# Set here the surfaces that will compose the mesh domain
meshDomain = gmsh.model.addPhysicalGroup(dim, [surf1,surf2,surf3, surf4, surf5, surf6], name='ContinuumDomain')

# ===  MESH CONFIGURATION ===============================================

# To see the faces of the elements
gmsh.option.setNumber('Mesh.SurfaceFaces', 1)

# To see the nodes of the mesh
gmsh.option.setNumber('Mesh.Points', 1)

# Configure transfinite meshing
gmsh.model.geo.mesh.setTransfiniteCurve(l1, 12)
gmsh.model.geo.mesh.setTransfiniteCurve(l2, 3)  
gmsh.model.geo.mesh.setTransfiniteCurve(l3, 4)
gmsh.model.geo.mesh.setTransfiniteCurve(l4, 12)  
gmsh.model.geo.mesh.setTransfiniteCurve(l5, 12)
gmsh.model.geo.mesh.setTransfiniteCurve(l6, 4)  
gmsh.model.geo.mesh.setTransfiniteCurve(l7, 12)
gmsh.model.geo.mesh.setTransfiniteCurve(l8, 12)
gmsh.model.geo.mesh.setTransfiniteCurve(l9, 3)
gmsh.model.geo.mesh.setTransfiniteCurve(l10, 12)
gmsh.model.geo.mesh.setTransfiniteCurve(l11, 3)
gmsh.model.geo.mesh.setTransfiniteCurve(l12, 12)
gmsh.model.geo.mesh.setTransfiniteCurve(l13, 4)
gmsh.model.geo.mesh.setTransfiniteCurve(l14, 4)
gmsh.model.geo.mesh.setTransfiniteCurve(l15, 3)
gmsh.model.geo.mesh.setTransfiniteCurve(l16, 4)

gmsh.model.geo.mesh.setTransfiniteSurface(surf1, "Left", [p1, p2, p10, p9])
gmsh.model.geo.mesh.setTransfiniteSurface(surf2, "Left", [p2, p3, p4, p10])
gmsh.model.geo.mesh.setTransfiniteSurface(surf3, "Left", [p4, p5, p7, p8])
gmsh.model.geo.mesh.setTransfiniteSurface(surf4, "Left", [p7, p6, p11, p8])
gmsh.model.geo.mesh.setTransfiniteSurface(surf5, "Left", [p8, p11, p1, p9])
gmsh.model.geo.mesh.setTransfiniteSurface(surf6, "Left", [p9, p10, p4, p8])

# Synchronize the model
gmsh.model.geo.synchronize()

# Generate the mesh
gmsh.model.mesh.generate(2)

# Convert to a quadratic mesh (serendipity elements)
gmsh.option.setNumber("Mesh.SecondOrderIncomplete", 1)
gmsh.model.mesh.setOrder(2)

# ===  RENUMBER THE NODES  ==============================================

old, new = gmsh.model.mesh.computeRenumbering('RCMK')
gmsh.model.mesh.renumberNodes(old, new)

# ===  MESH EXPORTATION ===============================================

# Get the nodes
nodeTags, nodeCoords = gmsh.model.mesh.getNodesForPhysicalGroup(dim, meshDomain)

# Reshape the node coordinates into a matrix
nodeCoords = nodeCoords.reshape((-1,3))

# Convert nodeCoords to a format suitable for MATLAB (e.g., a numpy array)
NODE = np.array(nodeCoords)
NODE = NODE[:, :2]

# Get the 2D elements
elemTypes, elemTags, elemNodeTags = gmsh.model.mesh.getElements(dim=2, tag=-1)

# Fill the elem list with the elements connectivity
elem = []
for etype, elem_connectivity in zip(elemTypes, elemNodeTags):
    # Get number of nodes per element
    _, _, _, num_nodes_per_elem, *_ = gmsh.model.mesh.getElementProperties(etype)
    
    # Reshape and map to local indices
    elem_connectivity = elem_connectivity.reshape((-1, num_nodes_per_elem))
    
    # Append each element as a list (row vector)
    for row in elem_connectivity:
        elem.append(row.tolist())

# === EXPORT TO MATLAB =====================================================

# Convert to column cell array for MATLAB
ELEM = np.empty((len(elem), 1), dtype=object)
for i, connectivity in enumerate(elem):
    ELEM[i, 0] = connectivity  

# Save as .mat file
scipy.io.savemat("MeshSlopeStabilityTransfiniteQuadratic.mat", {
    "node": NODE,
    "elem": ELEM
})

# Launch the GUI to see the results:
gmsh.fltk.run()
gmsh.finalize()