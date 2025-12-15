In ASAB, an experiment is implemented in a Python script.
In this context, an experiment can include several steps and also different measurements.
So it could also be considered as a workflow.
This Wiki page only describes the definition of an example executed using the module directly.
To learn how to use the ASAB tenant together with FINALES, please read the section [Using_the_ASAB_tenant](Using_the_ASAB_tenant.md).

The instructions given in this Section of the Wiki assume that you already cloned the ASAB repository, installed ASAB and got all the proprietary software products that are listed in [Additional_software_products](Additional_software_products.md).

# Structure of an experiment folder

The ASAB package comes with a directory named `example_experiment`.
This directory can be used as a starting point when implementing a new experiment.

The contents of this directory and their respective purposes are specified in the following.

- **`inputs`** - This subdirectory contains all the files that are needed to set up an experiment.

- **`chemicals.csv`** - This file describes all the chemicals that are used in an experiment. At least the InChIKey, a human readable name, the molar mass (in the unit g mol<sup>-1</sup>), and the density (in the unit g cm<sup>-1</sup>) need to be provided for each chemical. Each row in the CSV file specifies a chemical.

- **`edges.csv`** - Each edge that is available in your physical setup needs to correspond to a line in this file.
In ASAB, there exist _fixed_ edges with fixed start and end nodes.
Examples for such edges are measuring tubes inside instruments or the channels between the different outlets of a single valve.
Tubes that can be connected to different nodes as needed by the operator, are labelled as _available_ in the _flexibility_ column of the `edges.csv`. 
The _edge_ column in this file contains a label for the edge.
This label must be unique within the `edges.csv` and follows the naming scheme `<length in mm>-<ends>-<counter>`.
The `<ends>` in this naming comprise two characters to account for both ends. The labels are assigned as follows:

    - `X` for unknown ends. This is mostly relevant for _fixed_ edges.
    - `N` for "nut" if a fitting is mounted.
    - `F` for "flange" if the tube was treated with the flange machine.
    - `C` for "cut" if the tube is only cut with the razor blade.
    
    The _start_ and _end_ columns specify the names of the nodes that are connected by the respective edge.
    The ends of the tubes are given in the _ends_ column using the same naming as in the naming scheme of the edges.
    The _length_ column reports the length of the tubes in mm.
    The inner diameter of the tubes is given in mm in the column _diameter_.
    Based on the length and diameter of the tube, its dead volume can be calculated and is reported in the column _dead_volume_.
    The column _restriction_ contains information about the directionality of the edge.
    Per default, edges are `undirected`.
    This means that the liquid is allowed to be pumped through the tube in either direction.
    If an edge is marked as `undirected` in the `edges.csv`, this edge is created twice in the ASAB graph, once in either direction.
    In some situations it is, however, necessary to restrict the direction of flow. Such cases are for example the measuring cells of instruments that have a defined inlet and outlet.
    The _status_ column is prepared for a status monitoring of the system.
    This is currently not implemented, but could help to check, which tubes were used during an experiment, e.g. by changing their status from `empty` to `contaminated`, and subsequently clean only the relevant tubes and edges after the experiment is finished.

- **`example_experiment.py`** - This file contains a very basic experiment for measuring a density value of a liquid sample.
The information given in `<>` need to be completed by the user and this file can then be used to run an experiment or as a template for more advanced experiments.
When setting up your own experiment, you will most likely want to rename the file to better identify your experiment.

- **`experiment_config_template.py`** - Since the ASAB setup needs to consider its physical layout and software environment, this file provides information about the connected devices, units used and paths to external packages.
This may be specific for each experiment and you may not want to share all this information with others when sharing an experiment script.
Therefore, this file is kept separate from the experiment script.
Furthermore, you can access the information in this configuration file in various places in your experiment script, which makes this solution easier to maintain than hard coding the information in several places in the experiment script.

- **`nodes.csv`** - This file lists all the physical nodes available in the system.
The column _nodes_ collects the label of each node and the coordinates of the position of the node are given in the column _position_node_.
The position is relevant for the visualization of the graph after it is generated.
The position is not relevant in determining the shortest paths or similar.

- **`stockSolutions.csv`** - In this file, the operator can provide information about the stock solutions provided to the system for an experiment.
Each stock solution is identified by a human readable name (given in the column _name_) and a uuid (given in the column _ID_).
Furthermore, the name of the node that corresponds to aspirating from the vial of this stock solution is given in the column _reservoir_.
The column _pump_ gives the label of the node for the pump to which the stock solution is connected.
The mass in the unit g of the stock solution provided in the respective vial is given in the column _mass_total_ and the corresponding uncertainty in the unit g is given in the column _mass_total_uncertainty_. 
The density in g cm<sup>-3</sup>, the uncertainty of this value also in g cm<sup>-3</sup> and the temperature in °C, at which this density was determined, are given in the columns labelled _density_, _density_uncertainty_, and _density_temperature_.
The subsequent columns are alternatingly labelled by the InChIKey of the first chemical contained in the solution followed by a column labelled with the InChIKey followed by the addition `_uncertainty`.
These columns contain the mass of the component and its uncertainty, respectively.
Further chemicals are added by additional pairs of columns.
Finally, columns containing the batch number, the name of the manufacturer, the manufacturing dates and references labelled as _batch_, _manufacturer_, _manufacturing_date_, and _references_, respectively.
The _references_ column is typically used to add the sources of values such as e.g. the density etc.

- **`tubing.csv`** - This file represents the hardware setup realized using the non-fixed edges in the `edges.csv`.
The three columns in this file report the labels of the start node (in the column _start_) and the end node (in the column _end_) that are connected with the edge given in the column _edge_.
The label used in the column _edge_ must correspond to a label in the _edge_ column in `edges.csv`.

# Implementing an experiment starting from `example_experiment.py`

This section describes the recommended procedure to implement an experiment by using `example_experiment.py` as a basis.

1. Copy the folder `example_experiment` including all of the subdirectories and files inside to a directory of your choice. You may rename the copied folder if you like.

2. Edit the files in `example_experiment/inputs/` according to your experiments. The implementation of your experiment itself goes into `example_experiments/inputs/example_experiment.py`. You may rename the files `example_experiment.py` and `experiment_config_template.py`. If you rename `experiment_config_template.py`, make sure that you adjust the respective import in `example_experiment.py` accordingly.

3. Run the file `example_experiment.py` to execute your experiment.