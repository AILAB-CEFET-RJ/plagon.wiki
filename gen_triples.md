Esse script gera as triplas dos dados utilizando as tuples*****.pkl, geradas no script gen_tuples.py, e os stvecs, gerados no script gen_stvecs_for_docs.py, para filtrar as possíveis tuplas neutras e organizar as triplas com 3 informações de todas as possíveis sentenças armazenadas em vetores multidimensionais realizando a combinação entre as sentenças originais e as sentenças plagiadas, além de deixar um terceiro espaço para o dado de  similaridade(espaço na tripla utilizado para cálculo de distância estilométrica entre sentenças no decorrer do processo).

Arquivos gerados:

![triples](https://raw.githubusercontent.com/MLRG-CEFET-RJ/plagon/dev_pcs_jg/docs/triples.png)

Método:
 * get_stvecs_for_doc(doc_id) - método utilizado para realizar a leitura dos stvecs. 
 