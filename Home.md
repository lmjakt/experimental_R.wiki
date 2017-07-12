#experimental_R

This is nothing more than a set of R functions that I'm playing around with. The functions are primarily concerned with visualising data by providing some graphical primitives (eg. drawing of arcs) and putting these together to plot data in various ways.

Some examples (note the function names given here are not authoritative, and might be wrong):

1. `arcPoints` returns points in an arc
2. `lineArc` draw an arc
3. `polygonArc` draw an arc as a filled polygon
4. `connectingArc` draws arcs that connect points on circles
4. `plotPolar` plot x-y points using a circular x-axis (suitable for displaying properties of circular genomes)
5. `drawTable` plots a dataframe as a table, allowing some basic control of text formatting and backgrounds

The functions are written using base-r, and are expected to be modified appropriately for specific requirements; as such I try to maximise simplicity over function.
