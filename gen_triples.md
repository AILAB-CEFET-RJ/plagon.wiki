Esse script gera as triplas dos dados com informações de sentenças positivas, negativas e grau de similaridade utilizando as tuples*****.pkl geradas no script gen_tuples.py e os stvecs gerados no script gen_stvecs_for_docs.py.

Arquivos gerados:

![triples](https://raw.githubusercontent.com/MLRG-CEFET-RJ/plagon/dev_pcs_jg/docs/triples.png)

Método:
 * generate_tuples_unlimited(doc_id, ids_of_original_sentences, ids_of_plagiarized_sentences) - pega as informações guardadas no metadata.pkl junto com o tratamento de índices das sentenças originais e plagiadas, e as separa nas tuplas como sentenças similares, sentenças neutras e sentenças não similares.
 