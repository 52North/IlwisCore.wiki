The vertex iterator iterates through the vertices of a single geometry (also multi variant).

### Design Rationale
Operations on the vertices of a geometry are common-place in GIS software. As the vertices can be translated into a linear form ( taking holes and gaps into account) it makes perfect sense to have an iterator for the vertices. This enables integration with the STL algorithms and in general gives a higher level of abstraction. The iterator is designed as a random access iterator that gives access (R/W) to the coordinates of a vertex.

### Usage