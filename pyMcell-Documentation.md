Documentation for pyMcell

Function definitions:

    def create_species(world, name, D, is_2d)
    def create_release_site(world, scene, pos_vec3, diam_vec3, shape, number, mol_sym, name)
    def create_reaction(world, reactant, products, rate_constant, backward_rate_constant=None, surfs=None, name=None)
    def create_box_verts_elements(half_length)
    def mcell_create_poly_object(world, scene, poly_obj, mesh_temp)
    def create_count(world, where, mol_sym, file_path)
