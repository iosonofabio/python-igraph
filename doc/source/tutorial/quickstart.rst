===========
Quick Start
===========

This is a quick run-down on the basic operations in *igraph*, for those who are familiar with python coding and want to get started as fast as possible. It's also a great cheat sheet for people returning to *igraph* after a long time. For a more in depth tutorial, check out the `getting started <>`_ tutorial.

.. Please note that all links in this tutorial are placeholders, and are liable to change.

Constructing Graphs
===================

To construct an undirected graph by hand, we first add on the number of vertices we need, followed by the edges in a list. For an directed graph, use ``Graph(directed=True)``

.. code-block:: python

   # Construct a graph
    import igraph as ig
    g = ig.Graph()
    g.add_vertices(5)
    g.add_edges([(0, 2), (2, 4), (4, 1), (1, 3), (3, 0)])

If we need to delete vertices or edges, we need a list of their ids. Each vertex and edge will be assigned and ID, which is used to reference each object. If we don't know the id of a particular edge, but we know the two vertex endpoint ids, we can use ``get_eid()`` to retrieve the edge.

.. code-block:: python

   # Delete vertices and edges
    g.delete_vertices([4, 2])
    edge = g.get_eid(3, 0)
    g.delete_edges([edge])

Deleting vertices and edges can relabel the ids of other vertices and edges, so be careful when using IDs to reference objects. To keep track of specific vertices or edges, we can `assign them attributes<Setting Attributes>`_.

Also note that all the commands so far, we can replace lists of vertices/edges with a single instance of the vertex/edge that you want to add. For example, ``g.delete_vertices(3)`` will delete just vertex ID 3.


Generating Graphs
=================
To generate large graphs, use one of *igraph*'s many graph generators.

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

For a full list of graph generators, check out the `graph generator docs<https://igraph.org/c/doc/igraph-Generators.html>`_.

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

:attr:`~Graph.vs` and :attr:`~Graph.es` are vertex sequences and edge sequences. To set individual attributes, we can index them like arrays to obtain the underlying vertex/edge.

.. code-block:: python

   # Set individual attributes
    g.vs[2]["name"] = "Chicago"
    g.vs[2]["population"] = 2.71e+6
    g.es[1]["distance"] = 2960
    g.es[2]["distance"] = 1180

Note that to make things easier, *igraph* will accept vertex names almost anywhere it accepts vertex IDs!

Graph Properties
================

*igraph* supports a large variety of graph, vertex and edge properties which can queried. Here are a few common ones and their usages.

.. code-block:: python

   # Find graph properties
    g.is_connected()    # returns whether the graph is connected
    g.is_isomorphic(g2) # returns whether the two graphs are isomorphic

    # Find vertex properties
    g.vs[0].degree()    # returns the degree
    g.vs[0].neighbors() # returns the list of neighboring vertices
    g.vs[0].incident()  # returns the list of outgoing edges

    # Find a shortest path from New York to every other city
    paths = g.get_shortest_paths("New York", weights=g.es["distance"])

For a full list, check out `the Graph API<https://igraph.org/python/doc/api/igraph._igraph.GraphBase.html>`_.

Displaying Graphs
=================
To display a graph, first choose a layout algorithm.

.. code-block:: python

   # Plot a graph with vertices arranged in a circle
    layout = g.layout("circle")
    ig.plot(g, layout=layout)

    # Plot a graph with vertices arranged naturally (using the Kamada-Kawai Algorithm)
    layout = g.layout("kamada_kawai")
    ig.plot(g, layout=layout)

The ``label`` and ``color`` attributes of each vertex are used by default if not specified. Alternatively, they can be passed as a separate list into the ``plot()`` function too. ``bbox`` and ``margin`` can be used to adjust the size of the bounding box and margin as well. For a full list of arguments, check out the `tutorial<https://igraph.org/python/doc/tutorial/tutorial.html#layouts-and-plotting>`_

.. code-block:: python

   # Create a sample graph
    g = ig.Graph(n=3)
    g.add_edges([(0, 1), (1, 2), (2, 0)])
    g["title"] = "Cities of America"
    g.vs["name"] = ["New York", "San Francisco", "Los Angeles"]
    g.vs["population"] = [8622357, 874961, 4085014]
    g.es["distance"] = [4160, 559, 3980]

    # Plot out the graph
    layout = g.layout("kk")
    ig.plot(
        g,
        layout=layout,
        vertex_size=15,
        vertex_color=["lightblue", "orange", "orange"],
        vertex_shape=["rectangle","circle", "circle"],
        vertex_label=g.vs["name"],
        vertex_label_dist=3,
        edge_width=[dist/2000 for dist in g.es["distance"]],
        bbox=(500,500),
        margin=50
    )

.. figure:: ./figures/america.png
   :alt: The visual representation of our city network
   :align: center

   Our fully visualised map of America

Saving Graphs and Plots
=======================
To save the plot as an image file, add on the file location as an argument to :meth:`plot`. *igraph* will save the file in the same format as the extension specified in the file name.

.. code-block:: python

   # Save a graph as an image file
    ig.plot(g, "figures/america.png", layout=layout)
    ig.plot(g, "figures/america.jpg", layout=layout)
    ig.plot(g, "figures/america.pdf", layout=layout)

To save a graph in order for it to be loaded again by *igraph* or some other software, use :meth:`save` and :meth:`load`. *igraph* supports a range of standard graph format specifications, though if you would like to preserve attributes, it's best to stick with GraphML or GML. For a full list of supported graph formats, checkout `the tutorial.<https://igraph.org/python/tutorial/0.9.8/tutorial.html#saving-plots>`_

.. code-block:: python

   # Export and import a graph as a GML file.
    g.save("graphs/america.gml")
    g = ig.load("graphs/america.gml")

So... What now?
===============
By now, you should have an idea of how to use *igraph*'s capabilities to set up and plot your own graphs.

- If you're new to *igraph*, check out the `getting started<>`_ tutorial for a more in depth look into each of these functions.
- If you're looking to unlock more of *igraph*'s power, definitely check out the `advanced tutorial<>`_ for more detailed explanations on how to leverage *igraphs* features.