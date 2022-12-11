Script para gerar o metadata dos dados como um dicionário em um formato pkl, utiliza como input o pan_db
* metadata_dict
  > 1. 'sentences_ids' - ids das sentenças/fragmentos de texto salvos no database pan_db 
  > 2. 'article_ids' - ids dos artigos presentes no database pan_db
  > 3. 'author_ids' - ids dos autores dos artigos 
  > 4. 'isplag_flags' - flag de plágio para sentença/fragmento

Arquivo gerado:

![metadata](https://raw.githubusercontent.com/MLRG-CEFET-RJ/plagon/dev_pcs_jg/docs/metadata.png)

Método:
 * get_sentences_metadata - pega as sentenças do pan_db para serem utilizadas no script.
 