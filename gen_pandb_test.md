Esse script cria o database de teste com os dados extraídos do PAN11 corpus test e aloca na pasta data/ do processo. 

![database_test](https://raw.githubusercontent.com/MLRG-CEFET-RJ/plagon/dev_pcs_jg/docs/database_test.png)

Principais Métodos:
 * create_tables(c) - cria o database gerando as tabelas presentes no pan_db
 * delete_db_file(filename) - apaga o antigo database caso queira sobrescrever ou rodar novamente o script
 * populate_tables(c, tokenizer, srcdir) - utilizado para popular as tabelas do banco