# MATLAB Implementation of MSCG and V-MSCG

## Scalability Experiments

Set the current MATLAB folder to the root directory of this project and run:

```matlab
run_scalability_experiment
```

The program displays the numerical results corresponding to the table in the paper and saves them to:

`output/scalability/paper_table.csv`

## Single-Instance Experiment

To run an experiment for a single value of n, execute:

```matlab
run_single_instance
```

## Experimental Settings

The experiments are based on the parameterized TPN with 10 places and 10 transitions shown in Fig. 1 of the paper, with n ranging from 1 to 10. All model parameters and experimental settings are consistent with those presented in the paper.
