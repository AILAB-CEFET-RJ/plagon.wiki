Esse script gera os vetores das sentenças presentes no conjunto de dados de treino

![stvecs](https://raw.githubusercontent.com/MLRG-CEFET-RJ/plagon/dev_pcs_jg/docs/stvecs.png)

Seu código possui dois métodos:
 * create_tables(c) - cria o database gerando as tabelas presentes no pan_db
 * delete_db_file(filename) - apaga o antigo database caso queira sobrescrever ou rodar novamente o script