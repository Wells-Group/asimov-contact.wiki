# Input 
* marker - meshtags containing the contact surfaces 
* surfaces - array of meshtag values for contact surfaces 
* V - the function space 

# Member variables that are assigned 
* _marker(marker)
* _surfaces(surfaces)
* _V(V)
* _facets - array of vectors, where each vector contains the indices of the facets on one of the surfaces
* _facets_to_cells - AdjacencyList. If a facet with index f is contained within one of the surfaces then _facets_to_cells->links(f) returns the indices [cell, local_facet] for the facet with index f

# Changes needed for variable gap 
* create submeshes for surface