Esse script realiza o tratamento dos dados que serão utilizados para o treinamento, teste e validação da rede neural, gerando dados em formato .npy com os nomes ID**********.npy tal que cada arquivo é uma combinação entre duas triplas de um documento.

Arquivos gerados:

* ![datasets_test](https://raw.githubusercontent.com/MLRG-CEFET-RJ/plagon/dev_pcs_jg/docs/datasets_test.png)
* ![datasets_train](https://raw.githubusercontent.com/MLRG-CEFET-RJ/plagon/dev_pcs_jg/docs/datasets_train.png)
* ![datatsets_validation](https://raw.githubusercontent.com/MLRG-CEFET-RJ/plagon/dev_pcs_jg/docs/datatsets_validation.png)

Método:
 * gen_examples(subdir, files) - método utilizado para realizar a leitura e as combinações entre as triplas geradas no script gen_triples. 
 