To generate meshes that are not rectangular domains, you can use [Gmsh](https://gmsh.info/).

Here, you can find the mesh for a [slope stability example](https://github.com/dbcavalcanti/porousLab/blob/main/benchmarks/M/Example_SlopeStability.m).

The script will generate two .mat arrays: NODE and ELEM. These should be loaded in the Matlab workspace, as it is done in the [example](https://github.com/dbcavalcanti/porousLab/blob/main/benchmarks/M/Example_SlopeStability.m) using this mesh.

```python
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
p1  = gmsh.model.geo.addPoint( 0.0,  0.0, 0.0, lc)
p2  = gmsh.model.geo.addPoint(75.0,  0.0, 0.0, lc)
p3  = gmsh.model.geo.addPoint(75.0, 30.0, 0.0, lc)
p4  = gmsh.model.geo.addPoint(45.0, 30.0, 0.0, lc)
p5  = gmsh.model.geo.addPoint(35.0, 40.0, 0.0, lc)
p6  = gmsh.model.geo.addPoint( 0.0, 40.0, 0.0, lc)

# Horizontal lines of the domain
l1 = gmsh.model.geo.addLine(p1, p2)
l2 = gmsh.model.geo.addLine(p2, p3)
l3 = gmsh.model.geo.addLine(p3, p4)
l4 = gmsh.model.geo.addLine(p4, p5)
l5 = gmsh.model.geo.addLine(p5, p6)
l6 = gmsh.model.geo.addLine(p6, p1)

# Create closed curves
curv = gmsh.model.geo.addCurveLoop([l1, l2, l3, l4, l5, l6])

# Create the surface
surf = gmsh.model.geo.addPlaneSurface([curv])

# Combine the triangles to obtain quadrilateral elements
gmsh.model.geo.mesh.setRecombine(2, surf)

# Synchronize the model
gmsh.model.geo.synchronize()

# ===  DEFINITION OF THE PHYSICAL GROUPS =====================================

# Set here the surfaces that will compose the mesh domain
meshDomain = gmsh.model.addPhysicalGroup(dim, [surf], name='ContinuumDomain')

# Define additional physical groups to set the boundary conditions
gmsh.model.addPhysicalGroup(1, [l1],                  name='BottomBorder')
gmsh.model.addPhysicalGroup(1, [l2],    name='RightBorder')
gmsh.model.addPhysicalGroup(1, [l3,l4,l5],                  name='TopBorder')
gmsh.model.addPhysicalGroup(1, [l6], name='LeftBorder')

# ===  MESH CONFIGURATION ===============================================

# To see the faces of the elements
gmsh.option.setNumber('Mesh.SurfaceFaces', 1)

# To see the nodes of the mesh
gmsh.option.setNumber('Mesh.Points', 1)

# Generate the mesh
gmsh.option.setNumber("Mesh.Algorithm", 1)
gmsh.model.mesh.generate(2)

# ===  MESH EXPORTATION ===============================================

entitiesTags = gmsh.model.getEntitiesForPhysicalGroup(dim,meshDomain)

nodeTags, nodeCoords = gmsh.model.mesh.getNodesForPhysicalGroup(dim, meshDomain)

# Reshape the node coordinates into a matrix
nodeCoords = nodeCoords.reshape((-1,3))

# Specify the element type to get the info: 
#    2 - linear triangles
#    3 - linear quadrilaterals
elementType = 3

# Get the mesh elements for the entity (dim, tag):
elemTags, ELEM = gmsh.model.mesh.getElementsByType(elementType, -1)
ELEM = ELEM.reshape((-1,elementType+1))

# Convert nodeCoords to a format suitable for MATLAB (e.g., a numpy array)
NODE = np.array(nodeCoords)
NODE = NODE[:, :2]

# Fix the ELEM list to be consistent with Python's indexing
ELEM -= 1

# Resequence the list of nodes using the reverse Cuthill-Mckee algorithm
NODE, ELEM = resequenceNodes(NODE,ELEM)

# Save NODE to a .mat file
file_path = 'NODE.mat'
scipy.io.savemat(file_path, {'NODE': NODE})

# Convert nodeCoords to a format suitable for MATLAB (e.g., a numpy array)
ELEM_np = np.array(ELEM)

# Save NODE to a .mat file
file_path = 'ELEM.mat'
scipy.io.savemat(file_path, {'ELEM': ELEM_np})

# Launch the GUI to see the results:
gmsh.fltk.run()
gmsh.finalize()