Script de treinamento da rede cujo objetivo é gerar o modelo de rede neural siamesa de classificação de plágios em artigos. Esse script consome os dados em formato .npy gerados pelo gen_examples.

Arquivos gerados:

![model](https://raw.githubusercontent.com/MLRG-CEFET-RJ/plagon/dev_pcs_jg/docs/model.png)

Classe:
 * DataGenerator(keras.utils.Sequence) - classe utilizada pela rede com métodos lógicos que se utilizam da biblioteca do Keras para realizar o treinamento do modelo.

Métodos:
 * pearson_correlation(y_true, y_pred) - método para calcular o coeficiente de correlação de Pearson que mede o grau da correlação entre duas variáveis de escala métrica.
 * create_base_network(emb_shape) - método que aplica as camadas da rede, quantidade de neurônios utilizados e suas funções de ativação.
 * plot_losses(history) - método para plotar os resultados da rede em gráficos e exportar em .png.
 * get_partition(datasets_dir, subdir) - método auxiliar para realizar a leitura dos dados de gen_examples pela rede.
 

 