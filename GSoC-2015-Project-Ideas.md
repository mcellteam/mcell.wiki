## Parallelization of the MCell simulation engine

The MCell simulation engine currently is serial code. To deal effectively with  the ever growing complexity and size of state-of-the-art MCell models of cellular systems a parallel version of MCell is needed. The MCell code base (written in C) is already structured to take advantage of shared memory parallelism (SMP) and we do have an SMP prototype based on pthreads which however needs additional work. This project would involve taking the existing SMP prototype and develop it into a fully function parallel MCell code. 

* **Required knowledge:** This project requires good knowledge of the C programming language and experience with parallel programming, in particular pthreads.
* **Potential Mentor:**
* **Difficulty Level:** medium to hard

## Extend MCell’s reaction-diffusion engine to a space-filling molecule representation

For efficiency reasons, MCell currently uses point particles to represent diffusing and reaction molecules which is adequate for a wide range of questions. However, for a number of important biological problems it is critical to take into account the actual size of molecules (i.e., their space filling nature). We already have an initial space-filling prototype based on the Bullet 3D physics engine used extensively in the gaming industry. This project would take the existing prototype and develop it into a fully functional space-filling MCell code base. 

* **Required knowledge:** This project mainly requires good knowledge of C which MCell is written in. Since Bullet is written in C++ some C++ knowledge would also be very useful.
* **Potential Mentor:**
* **Difficulty Level:** medium to hard