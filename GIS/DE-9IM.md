---
tags:
  - GIS
---
The **Dimensionally Extended 9-Intersection Model (DE-9IM)** is a topological model and a standard used to describe the spatial relations of two regions.

## Model

$$
\operatorname{DE9IM}(a,b) = \begin{bmatrix}
\dim(I(a) \cap I(b)) & \dim(I(a) \cap B(b)) & \dim(I(a) \cap E(b)) \\
\dim(B(a) \cap I(b)) & \dim(B(a) \cap B(b)) & \dim(B(a) \cap E(b))\\
\dim(E(a) \cap I(b)) & \dim(E(a) \cap B(b)) & \dim(E(a) \cap E(b))
\end{bmatrix}
$$

$\dim$ is the dimension of the intersection ($\cap$) of the interior (I), boundary (B), and exterior (E) of geometries $a$ and $b$. 

![[Pasted image 20261213183644.png]]

![](https://pythongis.org/_images/DE-9IM_topology_interior_boundary_exterior.png)

| Type | Description                               |
| ---- | ----------------------------------------- |
| T    | Intersection exists                       |
| F    | Intersection is $\varnothing$             |
| *    | Does not matter                           |
| 0    | Intersection is a point (dimension = 0)   |
| 1    | Intersection is a line(dimension = 1)     |
| 2    | Intersection is a polygon (dimension = 2) |

![[Pasted image 20261213173840.png]]

DE-9IM String code is a 9-character text representation of the matrix. In this example is 212101212.

![[Pasted image 20261213182357.png]]

## Spatial Relationships of Intersects

![](https://pythongis.org/_images/spatial-relations.png)

## Resource

- wikipedia: https://en.wikipedia.org/wiki/DE-9IM
- https://note.com/pacificspatial/n/na7a53908b083
- PostGIS: https://postgis.net/docs/manual-3.5/zh_Hans/using_postgis_query.html
- [Zlatanova, S. (2016). Topological Relationships and Their Use. In S. Shekhar, H. Xiong, & X. Zhou (Eds.), Encyclopedia of GIS (pp. 1-21).](https://pure.tudelft.nl/ws/portalfiles/portal/9022748/TopologicalRelationshipsTheirUse.pdf)
- PythonGIS: https://pythongis.org/part2/chapter-06/nb/05-spatial-queries.html?utm_source=chatgpt.com