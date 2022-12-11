Script que realiza a criação do database de treino com os dados extraídos do PAN11 corpus train e aloca na pasta data/ do processo 

![pan_db](https://raw.githubusercontent.com/MLRG-CEFET-RJ/plagon/dev_pcs_jg/docs/database_train.png)

Principais Métodos:
 * create_tables(c) - cria o database gerando as tabelas presentes no pan_db
 * delete_db_file(filename) - apaga o antigo database caso queira sobrescrever ou rodar novamente o script
 * populate_tables(c, tokenizer, srcdir) - utilizado para popular as tabelas do banco