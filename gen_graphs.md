Script que utiliza os dados presentes pan_db_test para gerar os grafos de cada artigo com suas sentenças(plagiadas e originais) representadas como os nós do grafo e a distância de similaridade estilométrica representada nas arestas. São gerados 2 arquivos para cada artigo, um doc*****.txt e um doc*****.pkl com as infos de cada nó e sua aresta por linha.

Arquivos gerados:

![graphs](https://raw.githubusercontent.com/MLRG-CEFET-RJ/plagon/dev_pcs_jg/docs/graphs.png)

Método:
 * load_model(model_dir) - método para carregar o modelo da rede neural.
 

 