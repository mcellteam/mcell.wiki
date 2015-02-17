# Google Summer of Code 2015 Project Ideas

## Develop a web based graphical interface for designing, visualizing, and analyzing MCell models by means of modern web-programing tools like JavaScript, HTML5, and WebGL

Due to the often complex 3D nature of MCell models of biological systems, effective use of MCell requires good tools for designing, visualizing and analyzing simulation models. The availability of a web based GUI for this purpose would greatly facilitate the use of MCell by the biomedical research community and help make the software much more widely accessible. This project will include: a) development of back-end server code written in Go to interact with the MCell simulation engine and process simulation data; b) development of a web facing GUI front-end code in Javascript/HTML5/WebGL for creating 3D MCell models and displaying/analyzing 3D simulation data.

* **Required knowledge:** This project requires basic familiarity with web development technologies. Prior experience with Go is a plus but not required.
* **Potential Mentors:** Jacob Czech and Markus Dittrich
* **Difficulty Level:** medium

## Parallelization of the MCell simulation engine

The MCell simulation engine currently is serial code. To deal effectively with  the ever growing complexity and size of state-of-the-art MCell models of cellular systems a parallel version of MCell is needed. The MCell code base (written in C) is already structured to take advantage of shared memory parallelism (SMP) and we do have an SMP prototype based on pthreads which however needs additional work. This project would involve taking the existing SMP prototype and develop it into a fully function parallel MCell code.

* **Required knowledge:** This project requires good knowledge of the C programming language and experience with parallel programming, in particular pthreads.
* **Potential Mentors:** Jacob Czech and Markus Dittrich
* **Difficulty Level:** medium to hard

## Extend MCell’s reaction-diffusion engine to a space-filling molecule representation

For efficiency reasons, MCell currently uses point particles to represent diffusing and reaction molecules which is adequate for a wide range of questions. However, for a number of important biomedical problems it is critical to take into account the actual size of molecules (i.e., their space filling nature). We already have an initial space-filling prototype based on the Bullet 3D physics engine used extensively in the gaming industry. This project would take the existing MCell-Bullet prototype and develop it into a fully functional space-filling MCell code base.

* **Required knowledge:** This project mainly requires good knowledge of C which MCell is written in. Since Bullet is written in C++ some C++ knowledge would also be very useful.
* **Potential Mentors:** Jacob Czech and Markus Dittrich
* **Difficulty Level:** medium to hard