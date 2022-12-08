# gen_pan_db_train

Esse script cria o database abaixo e aloca na pasta data/ do processo 

![pan_db](https://raw.githubusercontent.com/MLRG-CEFET-RJ/plagon/dev_pcs_jg/docs/database_train.png)

Seu código possui um método para criar o database (create_tables(c)), que geram as tabelas presentes no pan_db, e um método para apagar o antigo database (delete_db_file(filename)) caso queira sobrescrever ou rodar novamente o script