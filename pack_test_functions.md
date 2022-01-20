Compute test functions on opposite surface in the points where quadrature points on current surface touch (are predicted to touch) the opposite surface 

# Input 
* origin_meshtag - index of surface over which we integrate 
* gap - gap function packed on that same surface 

# Output 
* test functions packed on facets

# Accessed member variables 
* _qp_phys - quadrature points on physical facets 
* _facet_maps - mapping facets on one surface to closest facet on other surface 
* _facets - vector containing facets in surface 
* _qp_ref_facets - quadrature points on reference facet (shape only - number of quadrature points)
* _marker->mesh - the underlying mesh 
* _V->element() - the finite element 
* _max_links - maximal number of facets any facet is mapped to in _facet_maps

# Functions called in namespace dolfinx_contact 
* get_basis_functions 
* sort_cells

# Changes needed for variable gap 
* _qp_phys should be computed on submesh with updated geometry 
* get_basis_functions has to operate on submesh (i.e., coordinate_dofs has to correspond to submesh)


