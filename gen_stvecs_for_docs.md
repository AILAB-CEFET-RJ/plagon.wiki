Script que gera os vetores multidimensionais das sentenças presentes no conjunto de dados de treino armazenados no pan_db.

![stvecs](https://raw.githubusercontent.com/MLRG-CEFET-RJ/plagon/dev_pcs_jg/docs/stvecs.png)

Em seu código é utilizado UniversalSentenceEncoder, uma classe capaz de fazer a leitura dos dados do pan_db e carregá-los em embeds, formato de pesos utilizado para o tratamento das informações dos textos armazenadas em vetores e exportadas em formato pickle(.pkl).

Método:
 * encode_sentence(self, sentence) - método para a leitura das sentenças/fragmentos do texto e carga dos embeds armazenados e retornados em np.array
 