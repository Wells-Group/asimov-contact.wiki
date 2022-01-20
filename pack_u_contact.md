Evaluate u on opposite surface at quadrature points of current surface 
# Input 
* origin_meshtag - index of current surface 
* gap - gap function packed at quadrature points 
# Output 
* u packed on facets, evaluated at opposite surface 

# Member variables accessed 
* _facet_maps
* _qp_phys - quadrature points on physical facets
* _qp_ref_facet - quadrature points on reference facet, only need number of points
* _facet_to_cells - maps facet index to [cell, local_facet] 
* _V->element()->block_size(); - the block size 

# Changes needed for variable gap
* _qp_phys computed on updated geometry
* eval routine to evaluate u at points given on the deformed surface 