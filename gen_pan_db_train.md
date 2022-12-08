# gen_pan_db_train

Esse script cria o database abaixo e aloca na pasta data/ do processo 

![pan_db](https://raw.githubusercontent.com/MLRG-CEFET-RJ/plagon/dev_pcs_jg/docs/database_train.png)

Seu código possui dois métodos:
 * create_tables(c) - cria o database gerando as tabelas presentes no pan_db
 * delete_db_file(filename) - apaga o antigo database caso queira sobrescrever ou rodar novamente o script