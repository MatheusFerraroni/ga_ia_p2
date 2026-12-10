# Feature selection with a genetic algorithm

Which input columns does a classifier need? Each candidate in this experiment is a binary mask over a dataset's features. A one keeps the column. A zero removes it. The search evolves masks by selection, crossover and mutation.

The [evaluation code](ia/model.py) fits a decision tree and averages weighted F1 over ten shuffled folds. The [project report](report.ipynb) compares configurations. The [saved runs](results) and [plots](plots) let you inspect the experiments without repeating the full sweep.

## Run a small search

This example uses the included [glass dataset](data/glass.csv) and stops after three generations. Run it from the project root in a Python 3.12 virtual environment.

```sh
python -m pip install numpy==1.26.4 pandas==2.2.3 scikit-learn==1.5.2 matplotlib
python main.py --dataset data/glass.csv --population 10 --iteration_limit 3 \
  --stop_criteria 1 --probs_type 0 --crossover_type 3 --crossover_rate 0.8 \
  --mutation_type 0 --mutation_rate 0.03 --use_threads 0 --cut_half_pop 0 \
  --replicate_best 0.1
```

The original coursework used Python 3.8. The versions above also run this example. Pandas 3 rejects a preprocessing assignment in this snapshot.

[main.py](main.py) looks up the target by CSV filename and writes a JSON history under `results/`. The output can contain the Python value `Infinity`, which strict JSON readers reject. Repeating the same configuration can overwrite its file. See [GA.py](GA.py) for the operators and [execute.sh](execute.sh) for the larger batch.

Treat F1 as the search objective. Preprocessing occurs before the folds and the search repeatedly consults their scores. Use a separate holdout to estimate performance on unseen data.

## Authors

Aissa Hadj, Lucas Zanco Ladeira, Matheus Ferraroni, Maria Vitória Rodrigues Oliveira and Oscar Ciceri.

Fork of the [team project](https://github.com/lucaslzl/mo416_p2_ga_ia) for Introduction to Artificial Intelligence (MO416), University of Campinas, 2020.
