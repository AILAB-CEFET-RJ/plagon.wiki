Esse script gera as tuplas dos dados presentes no pan_db em formato .pkl utilizando o metadata.pkl.


Arquivos gerados:

![tuples](https://raw.githubusercontent.com/MLRG-CEFET-RJ/plagon/dev_pcs_jg/docs/tuples.png)

Método:
 * generate_tuples_unlimited(doc_id, ids_of_original_sentences, ids_of_plagiarized_sentences) - pega as informações guardadas no metadata.pkl junto com o tratamento de índices das sentenças originais e plagiadas, e as separa nas tuplas como sentenças similares, sentenças neutras e sentenças não similares.
 