# Botnet Detection in IoT Devices with ICA and Random Forest

Code for the paper *Botnet Detection in IoT Devices Using Random Forest
Classifier with Independent Component Analysis*, published in the Journal of
Information and Communication Technology in 2022
([doi:10.32890/jict2022.21.2.3](https://doi.org/10.32890/jict2022.21.2.3)).

The study detects botnet traffic from IoT devices using transport-layer (UDP)
features. Each script reduces the 115 traffic features with one technique and
then trains one classifier on the result. Independent Component Analysis (ICA)
followed by a Random Forest classifier gave the best results. The paper reports
up to 99.99% accuracy and a prediction time of 0.12 seconds.

## Repository layout

| Folder | Feature reduction | Classifiers |
|---|---|---|
| `ICA/` | Independent Component Analysis, 5 components | Random Forest, SVM, KNN, Naive Bayes |
| `PCA/` | Principal Component Analysis | Random Forest, SVM, KNN, Naive Bayes |
| `High Correlation/` | Drop highly correlated features | Random Forest, SVM, KNN, Naive Bayes |
| `Random Forest Regression/` | Keep features a Random Forest regressor ranks as important | Random Forest, SVM, KNN, Naive Bayes |

`Full paper.pdf` is the published paper, shared under its CC BY 4.0 license.

## Data

The scripts use the N-BaIoT dataset (Meidan et al., 2018) from the
[UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/442/detection+of+iot+botnet+attacks+n+baiot).
The paper uses two of its devices, `Provision_PT_737E_Security_Camera` and
`Ecobee_Thermostat`. The paper also evaluates on the Aposemat IoT-23 dataset,
which this repository does not include code for.

For one device, download its `benign_traffic.csv` and its UDP attack file
`udp.csv`, and place both in the folder you run the scripts from. The data
files are not in this repository.

## Setup and run

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cd data            # holds benign_traffic.csv and udp.csv
python "../ICA/ICA_RFC_UDP.py"
```

Each script prints its confusion matrix and accuracy and shows its plots.
The scripts were written in 2022. In 2026 they were updated to run on current
pandas and scikit-learn, without changing the method.

## Citation

```bibtex
@article{akash2022botnet,
  author  = {Akash, Nazmus Sakib and Rouf, Shakir and Jahan, Sigma and Chowdhury, Amlan and Chakrabarty, Amitabha and Uddin, Jia},
  title   = {Botnet Detection in IoT Devices Using Random Forest Classifier with Independent Component Analysis},
  journal = {Journal of Information and Communication Technology},
  volume  = {21},
  number  = {2},
  pages   = {201--232},
  year    = {2022},
  doi     = {10.32890/jict2022.21.2.3}
}
```

## License

MIT (see [LICENSE](LICENSE)). The paper PDF is CC BY 4.0.
