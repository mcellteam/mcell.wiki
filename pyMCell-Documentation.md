Documentation for pyMCell

Function definitions:

Functions that begin with "mcell_" are basically straight swig wrapped c code (specifically the stuff we were exposing for libmcell). Obviously, the way you would design a c api versus a python api are very different. You want to play to the strengths of the language. Python code should feel pythonic; it should use python idioms. Right now, it doesn't do that, but we're slowly moving in the right direction.

Most of the functions require the "world" object, which basically contains all the information about the running simulation. This will probably always be the case unless we do a massive rewrite of MCell. 

    def create_species(self, world, name, D, is_2d)

create_species generates an mcell_species_spec and then fills the structure with basic information      (provided by the function arguments) and then uses the swig wrapped c function mcell_create_species 

    def create_release_site(world, scene, pos_vec3, diam_vec3, shape, number, mol_sym, name)

create_release_site generates a release site (named "name") with diameter diam_vec at position pos_vec3. The release site will release the molecule described by mol_sym and it will release the the number of molecules given by number. The function starts by generating two vector3 structures for the position and diameter of the release site. Then it uses the swig wrapped c functions mcell_add_to_species_list and mcell_create_geometrical_release_site to generate a list using the molecule provided as an argument in create_release_site (mol_sym) and with the list generate the release site using the rest of the arguments given in create_release_site.

    def create_reaction(world, reactant, products, rate_constant, backward_rate_constant=None, surfs=None, name=None)

create_reaction creates a reaction between the molecules provided in reactants which produces the moleculues provided in products. The rate of the reaction is given as an argument. Other details may be provided. The function begins by inspecting whether or not a mcell species struct (mcell species list) named surf was given. If not, the function generates a NULL one. The function then describes the reaction directions and rates whether reversible (given by backward_rate_constant) or not using the function mcell_create_reaction_rates. finally the reaction is generated using mcell_add_reaction_simplified which is a wrapper function for the swig wrapped c function mcell_add_reaction with some of the more specific details provided by mcell_add_reaction_simplified (subject to change with further development?).

    def create_box_verts_elements(half_length)
    def mcell_create_poly_object(world, scene, poly_obj, mesh_temp)
    def create_count(world, where, mol_sym, file_path)
