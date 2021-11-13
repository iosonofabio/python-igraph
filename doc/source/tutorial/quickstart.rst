===========
Quick Start
===========

This is a quick run-down on some of the basic operations in *igraph*, for those who are familiar with python coding and just want to get started as fast as possible. For a bit more of a information on what each of these commands do, check out the `getting started<>`_ tutorial.

.. TODO: Table of contents
.. TODO: Fill in empty links

Constructing a Graph
====================

To construct a graph by hand, we first add on the number of vertices we need, followed by the edges in a list. To make a directed graph, use ``ig.Graph(directed=True)``

.. code-block:: python

   # Construct a graph
    import igraph as ig
    g = ig.Graph()
    g.add_vertices(5)
    g.add_edges([(0, 2), (2, 4), (4, 1), (1, 3), (3, 0)])

If we need to delete vertices or edges, we need a list of their ids. If we don't know the id of a particular edge, but we know the two vertex endpoint ids, we can use ``get_eid()`` to retrieve the edge.

.. code-block:: python

   # Delete vertices and edges
    g.delete_vertices([4, 2])
    edge = g.get_eid(3, 0)
    g.delete_edges([edge])

Be careful when deleting vertices and edges, since it can change the ids of the other vertices and edges. To keep track of specific vertices or edges, we can `assign them attributes<Setting Attributes>`_.

For all these commands, you can replace a list with a single instance of the vertex or edge that you want to add.

Generating a Graph
==================
To generate large graphs, use one of *igraph*'s many graph generators. For a full list of graph generators, check out the `graph generator docs<https://igraph.org/c/doc/igraph-Generators.html>`_.

.. code-block:: python

   # Generate a complete 5 vertex graph
    g_full = ig.Full(n=5)

    # Generate a 4 vertex ring graph.
    # Set circular to False to obtain a line graph
    g_ring = ig.Ring(n=4, circular=True)

    # Generate a 3 by 3 grid of vertices
    g_lattice = ig.Lattice(dim=[3,3], circular=False)

    # Generate a 7 vertex random graph, with each edge existing with probability 0.5
    g_random = ig.Erdos_Renyi(n=7, p=0.5)


Setting Attributes
==================
Each *igraph* Graph, vertex and edge contains a dictionary which can be used to assign attributes to each item. An attribute key must be a string, and that the attribute value can be any python object.

.. code-block:: python

   # Create a graph with 3 vertices
    g = ig.Graph(n=3)
    g.add_edges([(0, 1), (1, 2), (2, 0)])

    # Set attributes of graph, nodes, and edges
    g["title"] = "Cities of America"
    g.vs["name"] = ["New York City", "San Francisco", "Los Angeles"]
    g.vs["population"] = [8.62e+6, 8.74e+5, 4.08e+6]
    g.es["distance"] = [4160, 559, 3980]

``g.vs`` and ``g.es`` return vertex sequences and edge sequences. To set individual attributes, we can index them like arrays to obtain the underlying vertex/edge.

.. code-block:: python

   # Set individual attributes
    g.vs[2]["name"] = "Chicago"
    g.vs[2]["population"] = 2.71e+6
    g.es[1]["distance"] = 2960
    g.es[2]["distance"] = 1180

Graph Properties
================

Here are a couple of basic graph properties to reference from. For a full list, check out `the API<>`_

.. code-block:: python

   # Graph properties
    g.is_simple()       # returns whether the graph is simple (no multiple edges or self loops)
    g.is_connected()    # returns whether the graph is connected
    g.is_isomorphic(g2) # returns whether the two graphs are isomorphic

    # Vertex properties
    g.vs[0].degree()    # returns the degree
    g.vs[0].neighbors() # returns a list of neighbors as vertex ids

.. TODO: Add some more common properties, like shortest path or checking whether two nodes are connected. People using quick start are competent, so more advanced stuff like edge betweeness is suitable here.

Displaying Graphs
=================
To display a graph, first choose a layout algorithm.

.. code-block:: python

   # Plot a graph with vertices arranged in a circle
    layout = g.layout("circle")
    ig.plot(g, layout=layout)

    # Plot a graph with vertices arranged more naturally (Kamada-Kawai Algorithm)
    layout = g.layout("kamada_kawai")
    ig.plot(g, layout=layout)

The ``label`` and ``color`` attributes of each vertex are used by default. Alternatively, they can be passed as a separate list into the ``plot()`` function too.

.. TODO Finish off this section

Saving Graphs
=============