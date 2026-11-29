####################################
merge: Merge multiple fonts into one
####################################

.. rubric:: Overview:
   :heading-level: 2

:mod:`fontTools.merge` provides both a library and a command line interface
(``fonttools merge``) for merging multiple fonts together.

Run ``fonttools merge --help`` (or ``pyftmerge --help``) to list the command-line
options. ``-h`` is also supported. Help is written to standard output without
opening any font or input-list files.

If the merged BMP mapping exceeds the 16-bit limits of a ``cmap`` format 4
subtable, the merger keeps the complete mapping in format 12. If the first
input font has a Windows format 4 subtable, the merger retains a compatible
format 4 subtable so that Windows can load the result. It keeps mappings from
that input subtable that agree with the merged mapping and fit in format 4.
A reader needs format 12 to use the full character coverage. Unicode variation
mappings are retained, and BMP maps that fit in format 4 keep their representation.

.. autoclass:: fontTools.merge.Merger
   :members:
   :undoc-members:
