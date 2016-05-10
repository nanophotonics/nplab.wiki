The data browser is a powerful way to look at the contents of an HDF5 file, plotting different datasets in different ways.  It's based on a plugin system, where you can pick how you want the data rendered and the most suitable method is chosen automatically.

The easiest way to pop up the data browser is to call ``show_gui()`` on the current data file:

        import nplab
        df = nplab.current_datafile()
        df.show_gui()

It's worth knowing that you can do this on any datafile that's opened using our wrapper code (see `nplab.datafile.DataFile`), and that it's possible to plot data in variables as well, so long as they are in the right format - they need to look like HDF5 datasets or groups, so use an `ArrayWithAttrs` (`nplab.utils.array_with_attrs.ArrayWithAttrs`) to wrap an array such that it looks like a dataset.

If you're generating a new sort of data that isn't plotted nicely by the existing plugins, it's easy to write a new one - just have a look at the existing renderers and copy one that looks appropriate.