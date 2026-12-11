# AI for Business – Final Course Portfolio

This portfolio brings together seven course projects covering machine learning, model evaluation, dimensionality reduction, neural networks, and natural language processing. The original submissions are organized in [Google Drive](https://drive.google.com/drive/folders/1-rBB1EgL0oaBdY8ERl_qGI5c8Wd3wQzi).

## Project portfolio

| Chapter | Project and original submission | Methods and recorded findings | Potential business application |
|---|---|---|---|
| 1 | [Machine Learning Review (PDF)](https://drive.google.com/file/d/1QY7oVjqA2jyoeGC67PI1H-hTkw6BYMCH/view) | California housing visualization; linear regression, decision tree, random forest, grid and randomized search. Reported RMSE: linear regression 68,647.96; forest cross-validation 46,938.21; randomized search best mean RMSE 42,107. | Property valuation and forecasting. |
| 3 | [Classification](https://drive.google.com/file/d/1NwBmq9swDyrDK_ZE0KxNG1nyTUPrzLyL/view) | MNIST digit-3 classifier using SGD; accuracy 95.35%, precision 97.89%, recall 55.15%, ROC-AUC 0.9679. | Document recognition and classification workflows. |
| 5 | [Support Vector Machines](https://drive.google.com/file/d/1j43kdPlaUOutv6wnphz_sfKYAT2bu9Yn/view) | Wine dataset; feature scaling, LinearSVC, kernel SVC and randomized hyperparameter search. Best recorded cross-validation score 99.26%. | Product quality classification. |
| 6 | [Decision Trees](https://drive.google.com/file/d/14dvPi7lqrjKKY2f8dlntjP-SKVbOT3iI/view) | Moons dataset, grid search and majority voting across trees. Test accuracy rose from 85.95% for the tuned tree to 87.30% for majority voting. | Decision support and ensemble-based risk classification. |
| 8 | [Dimensionality Reduction](https://drive.google.com/file/d/1rb87tHduDYZH_IIyZhD3cywLcsD4tZ8_/view) | MNIST, PCA retaining 95% variance, t-SNE, LLE and MDS. PCA changed random forest accuracy from 97.05% to 94.88% and SGD accuracy from 87.40% to 89.59%. | High-dimensional analytics and exploratory visualization. |
| 10 | [Artificial Neural Networks](https://drive.google.com/file/d/1WLatnSzrWkDctCOhI9dq-Jnlx84rNJmZ/view) | Keras MLP on MNIST, learning-rate exploration, early stopping, checkpointing and TensorBoard. Recorded test accuracy 97.49%. | Image recognition and potential anomaly detection. |
| 16 | [Natural Language Processing](https://drive.google.com/file/d/1m7a6c4YtT_ryi8YBtd6LplqTSmrmUBup/view) | SMS spam classification using tokenization, Bag-of-Words and a dense neural network. Recorded test accuracy 98.72%; 12 spam messages missed and one legitimate message flagged. | Spam filtering and message triage. |

## Final course reflection

The projects illustrate how AI can support business decisions when a model is selected and evaluated according to the problem. Housing prediction demonstrates the importance of comparing regression models using error metrics. The digit classification exercise shows why accuracy alone is insufficient: a model can have high precision while still missing a substantial proportion of positive cases. The decision tree and SVM exercises illustrate the value of hyperparameter tuning and validation.

Dimensionality reduction demonstrates that preprocessing does not improve every algorithm equally. PCA reduced random forest accuracy in the recorded experiment but improved SGD accuracy. Neural network training introduces validation, checkpointing and early stopping, while SMS classification demonstrates how text can be transformed into numerical features and evaluated on unseen messages.

These concepts are relevant to business applications such as forecasting, document processing, quality control, fraud detection and cloud operations monitoring. A practical AI solution should account for data quality, privacy, the cost of incorrect predictions, model interpretability and continued performance monitoring. The recorded experiments provide examples of why model performance should be assessed using several relevant metrics rather than a single accuracy figure.

## AI usage statement

ChatGPT assisted with understanding assignment concepts, code guidance and troubleshooting, evaluation metrics, notebook organization, explanations and reflections, as documented in the individual submissions. The neural network notebook also identifies assistance with its network diagram and TensorBoard setup. The NLP notebook discloses assistance writing notebook code and organizing evaluation. ChatGPT additionally reviewed the saved project files and drafted this portfolio README, summaries and course reflection. The original project files remain unchanged. This statement describes documented assistance and is not a claim that every project was completed independently.

## Access and reproducibility

Open the linked PDF or notebooks in Google Drive. The notebook files can be opened in Google Colab; rerunning them may require the dependencies and datasets referenced in their code. Reported metrics above are taken from saved assignment outputs, not a new execution. Business applications are illustrative rather than claims of production deployments.
