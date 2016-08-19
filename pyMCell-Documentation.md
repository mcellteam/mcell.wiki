Documentation for pyMCell

Function definitions:

Functions that begin with "mcell_" are basically straight swig wrapped c code (specifically the stuff we were exposing for libmcell). Obviously, the way you would design a c api versus a python api are very different. You want to play to the strengths of the language. Python code should feel pythonic; it should use python idioms. Right now, it doesn't do that, but we're slowly moving in the right direction.

Most of the functions require the "world" object, which basically contains all the information about the running simulation. This will probably always be the case unless we do a massive rewrite of MCell. The functions described below are a higher level representation of the swig wrapped c functions. They are the beginning of a transition from the basic swig wrapped c code to a more pythonic interface. Most are made to help the user accomplish tasks without having to call some of the less intuitive c functions. Some simply save the user from having to write code that is superfluous for understanding the simulation but important for the transition from c to python. 

    def create_count(self, world, where, mol_sym, file_path)

Create count generates a reaction output block so that a molecule can is initialized to be counted in a specific region. It packages the swig wrapped mcell functions mcell_create_count, mcell_create_new_output_set and mcell_add_reaction_output_block. Therefore the user simply provides where the want the count, which molecule they want to count and the file path where the want the information output.

    def create_species(self, world, name, D, is_2d)

create_species generates an mcell_species_spec and then fills the structure with basic information      (provided by the function arguments) and then uses the swig wrapped c function mcell_create_species 

    def create_release_site(world, scene, pos_vec3, diam_vec3, shape, number, mol_sym, name)

create_release_site generates a release site (named "name") with diameter diam_vec at position pos_vec3. The release site will release the molecule described by mol_sym and it will release the the number of molecules given by number. The function starts by generating two vector3 structures for the position and diameter of the release site. Then it uses the swig wrapped c functions mcell_add_to_species_list and mcell_create_geometrical_release_site to generate a list using the molecule provided as an argument in create_release_site (mol_sym) and with the list generate the release site using the rest of the arguments given in create_release_site.

    def create_reaction(world, reactant, products, rate_constant, backward_rate_constant=None, surfs=None, name=None)

create_reaction creates a reaction between the molecules provided in reactants which produces the moleculues provided in products. The rate of the reaction is given as an argument. Other details may be provided. The function begins by inspecting whether or not a mcell species struct (mcell species list) named surf was given. If not, the function generates a NULL one. The function then describes the reaction directions and rates whether reversible (given by backward_rate_constant) or not using the function mcell_create_reaction_rates. finally the reaction is generated using mcell_add_reaction_simplified which is a wrapper function for the swig wrapped c function mcell_add_reaction with some of the more specific details provided by mcell_add_reaction_simplified (subject to change with further development?).

    def create_box_verts_elements(half_length)

create_box_verts_elements creates verteces and edges of a basic cube with volume (2*half_length)^3 centered about the orirgin.

    create_instance_object(self, world, name)

create_instance_object is the same as mcell_create_instance_object.

    create_surf_class(self, world, name)

Next we describe the swig wrapped c functions used in test_api.py.


    mcell_add_to_species_list(mcell_symbol *species_ptr, bool is_oriented, int orientation, struct mcell_species *species_list)

    mcell_set_time_step(state, 1e-6)

    mcell_set_iterations(state, 1000)

    mcell_create_species(MCELL_STATE *state, struct mcell_species_spec *species, mcell_symbol **species_ptr) 

    mcell_create_reaction_rates(int forwardRateType, double forwardRateConstant, int backwardRateType, double backwardRateConstant)

    mcell_add_reaction(struct notifications *notify, double **r_step_release, struct sym_table_head *rxn_sym_table, u_int radial_subdivisions, double vacancy_search_dist2, struct mcell_species *reactants, struct reaction_arrow *react_arrow, struct mcell_species *surf_class, struct mcell_species *products, struct sym_entry *pathname, struct reaction_rates *rates, const char *forward_rate_filename, const char *backward_rate_filename)
 
    mcell_delete_species_list(struct mcell_species *species)

    mcell_create_surf_class( MCELL_STATE *state, char *surf_class_name, mcell_symbol **sc_sym)

    mcell_add_mol_release_to_surf_class(MCELL_STATE *state, struct sym_entry *sc_sym, struct mcell_species *sm_info, double quantity, int density_or_num, struct sm_dat *smd_list)

    mcell_add_mol_release_to_surf_class(MCELL_STATE *state, struct sym_entry *sc_sym, struct mcell_species *sm_info, double quantity, int density_or_num, struct sm_dat *smd_list) 

    mcell_add_surf_class_properties(MCELL_STATE *state, int reaction_type, mcell_symbol *sc_sym, mcell_symbol *reactant_sym, short orient) 

    mcell_delete_species_list(struct mcell_species *species)

    mcell_create_instance_object(MCELL_STATE *state, char *name, struct object **new_obj) 

    mcell_add_to_vertex_list(double x, double y, double z, struct vertex_list *vertices)

    mcell_add_to_connection_list(int v1, int v2, int v3, struct element_connection_list *elements)

    mcell_create_poly_object(MCELL_STATE *state, struct object *parent, struct poly_object *poly_obj, struct object **new_obj)

    mcell_create_region(MCELL_STATE *state, struct object *obj_ptr, char *name) 

    mcell_add_to_region_list(struct element_list *elements, u_int region_idx)

    mcell_set_region_elements(struct region *rgn, struct element_list *elements, int normalize_now)

    mcell_assign_surf_class_to_region(struct sym_entry *sc_sym, struct region *rgn) 

    mcell_create_geometrical_release_site(MCELL_STATE *state, struct object *parent, char *site_name, int shape, struct vector3 *position, struct vector3 *diameter, struct mcell_species *mol, double num_molecules, double rel_prob, char *pattern_name, struct object **new_obj)

    make_new_object(MCELL_STATE *state, char *obj_name, int *error_code)

    mcell_create_count(MCELL_STATE *state, struct sym_entry *target, short orientation, struct sym_entry *location, int report_flags, char *custom_header, struct output_column_list *count_list)

    mcell_create_new_output_set(char *comment, int exact_time, struct output_column *col_head, int file_flags, char *outfile_name)


    mcell_add_reaction_output_block(MCELL_STATE *state, struct output_set_list *osets, int buffer_size, struct output_times_inlist *otimes)

    mcell_create_viz_output(MCELL_STATE *state, char *filename, struct mcell_species *mol_viz_list, long long start, long long end, long long step) 
