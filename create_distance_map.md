This function creates an AdjacencyList mapping from the quadrature points of one surface to the closest facet on another surface
# Input 
* puppet_mt - surface index for surface from which we map 
* candidate_mt - surface index of surface which we map to 
# Member variables that are assigned within this function
* _qp_ref_facet  - quadrature points on reference facet
* _qw_ref_facet - quadrature weights
* _qp_phys[puppet_mt] - calls create_q_phys, computes the quadrature points on physical facets for surface with index puppet_mt
* _phi_ref_facets - facet quadrature points on reference cell
* _max_links - calls max_links(puppet_mt)

# Member variables accessed/used
* _quadrature_degree - the quadrature degree assumed to be constant for the whole problem/domain
* _qp_phys[puppet_mt]
* _facets - the vectors containing the facets for the two surfaces 


# Changes needed for variable gap 
* _qp_phys has to be computed on submesh with updated geometry
* create_midpoint_tree/BoundingBoxTree/compute_closest_entity have to use submesh with updated geometry 

# Changes needed to run in parallel

# Changes needed to improve structure of code 