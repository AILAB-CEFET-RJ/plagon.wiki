# Scripts e Dados gerados

### [gen_pan_db_train.py](https://github.com/MLRG-CEFET-RJ/plagon/wiki/gen_pan_db_train) - código para gerar database dos dados de treino (PAN11 corpus train)
* pan_db

### [gen_stvecs_for_docs.py](https://github.com/MLRG-CEFET-RJ/plagon/wiki/gen_stvecs_for_docs) - código para gerar os vetores de sentença
* stvecs/stvecs*****.pkl

### [gen_metadata.py](https://github.com/MLRG-CEFET-RJ/plagon/wiki/gen_metadata) - código para gerar o metadata dos dados presentes no pan_db gerado
* pkl/metadata.pkl 

### [gen_tuples.py](https://github.com/MLRG-CEFET-RJ/plagon/wiki/gen_tuples) - código para gerar as tuplas a partir do metadata.pkl
* tuples/tuples*****.pkl

### [gen_triples.py](https://github.com/MLRG-CEFET-RJ/plagon/wiki/gen_triples) - código para gerar as triplas com target a partir das tuplas*****.pkl
* triples/triples*****.pkl

### [gen_examples.py](https://github.com/MLRG-CEFET-RJ/plagon/wiki/gen_examples) - código para gerar os exemplos consumidos pela rede neural utilizando as triples*****.pkl
* dataset*/test
* dataset*/train
* dataset*/validation

### [train.py](https://github.com/MLRG-CEFET-RJ/plagon/wiki/train) - código de treinamento da rede neural que consome dataset*
* models/siamese_model/model_arch.json
* models/siamese_model/model_weights.hdf5

### [gen_pandb_test.py](https://github.com/MLRG-CEFET-RJ/plagon/wiki/gen_pandb_test) - código para gerar database dos dados de test(PAN11 corpus test)
* pan_db_test

### [gen_graphs.py](https://github.com/MLRG-CEFET-RJ/plagon/wiki/gen_graphs) - código para gerar os possíveis grafos a partir dos dados de teste (PAN11 corpus test) com o uso do modelo gerado (siamese_model)
* graphs/doc*****.pkl
* graphs/doc*****.txt