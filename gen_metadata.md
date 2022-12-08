Esse script gera o metadata dos dados presentes no pan_db em um formato pkl através de um dicionário
* metadata_dict
  > 1. 'sentences_ids' - ids das sentenças/fragmentos de texto salvos no database pan_db 
  > 2. 'article_ids' - ids dos artigos presentes no database pan_db
  > 3. 'author_ids' - ids dos autores dos artigos 
  > 4. 'isplag_flags' - flag de plágio para sentença/fragmento

Arquivo gerado:

![metadata](https://raw.githubusercontent.com/MLRG-CEFET-RJ/plagon/dev_pcs_jg/docs/metadata.png)

Método:
 * get_sentences_metadata - pega as sentenças do pan_db para serem utilizadas no script.
 