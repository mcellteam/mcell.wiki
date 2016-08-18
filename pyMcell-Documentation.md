Documentation for pyMcell

Function definitions:

Functions that begin with "mcell_" are basically straight swig wrapped c code (specifically the stuff we were exposing for libmcell). Obviously, the way you would design a c api versus a python api are very different. You want to play to the strengths of the language. Python code should feel pythonic; it should use python idioms. Right now, it doesn't do that, but we're slowly moving in the right direction.

Most of the functions require the "world" object, which basically contains all the information about the running simulation. This will probably always be the case unless we do a massive rewrite of MCell. 

    def create_species(self, world, name, D, is_2d)

        create_species generates an mcell_species_spec and then fills the structure with basic information      (provided by the function arguments) and then uses the swig wrapped c function mcell_create_species 

    def create_release_site(world, scene, pos_vec3, diam_vec3, shape, number, mol_sym, name)
    def create_reaction(world, reactant, products, rate_constant, backward_rate_constant=None, surfs=None, name=None)
    def create_box_verts_elements(half_length)
    def mcell_create_poly_object(world, scene, poly_obj, mesh_temp)
    def create_count(world, where, mol_sym, file_path)
