Script para gerar as tuplas em formato .pkl das informações presentes no pan_db armazenando id do documento/artigo, ids de sentenças plagiadas e ids de sentenças originais do documento utilizando o metadata.pkl como input.


Arquivos gerados:

![tuples](https://raw.githubusercontent.com/MLRG-CEFET-RJ/plagon/dev_pcs_jg/docs/tuples.png)

Método:
 * generate_tuples_unlimited(doc_id, ids_of_original_sentences, ids_of_plagiarized_sentences) - pega as informações guardadas no metadata.pkl junto com o tratamento de índices das sentenças originais e plagiadas, e as separa nas tuplas.
 