Durante o desenvolvimento do projeto foi preciso realizar algumas atualizações, uma delas foi o dockerfile com as configurações de dependências necessárias para o projeto funcionar com o docker.

* [Commit - alteração Dockerfile](https://github.com/MLRG-CEFET-RJ/plagon/commit/731f2806f24d32eba2e0828cdfcb4e4160656cfe)

Foi incluso o Universal Sentence Encode (existe uma page própria tratando a respeito desse nesse [link](https://github.com/MLRG-CEFET-RJ/plagon/wiki/Universal-Sentence-Encoder))

Incluímos um script faltante para o funcionamento do treinamento da rede, o [gen_examples](https://github.com/MLRG-CEFET-RJ/plagon/wiki/gen_examples)

* [Commit - inclusão gen_examples.py](https://github.com/MLRG-CEFET-RJ/plagon/commit/fd8ff15fffaf3a3d4895f9085b6dfebb0d2588c0)

Os scritps gen_metadata, gen_graphs e gen_tuples foram parametrizados 

* [Commit - parametrização gen_graphs e gen_metadata](https://github.com/MLRG-CEFET-RJ/plagon/commit/6ffb75a2dc8792e909ce551b31b8910e934f9249) 
* [Commit - parametrização gen_tuples](https://github.com/MLRG-CEFET-RJ/plagon/commit/ddc409bc3387c0d67a0e8a76fbfe17d27c490242)

Foi aplicado uma correção no [gen_pandb_train](https://github.com/MLRG-CEFET-RJ/plagon/wiki/gen_pandb_train) para corrigir o salvamento dos dados de offset e length das sentenças plagiadas dos XML

* [Commit - Correção gen_pandb_train](https://github.com/MLRG-CEFET-RJ/plagon/commit/5dc6942631374d828ed916ec369a7d478252b129)

Incluímos o script de criação do database de teste

* [Commit - inclusão gen_pandb_test](https://github.com/MLRG-CEFET-RJ/plagon/commit/b33cda36a3091447d6098b7e3cd9e998df00d185)

Houve um ajuste n índice para pegar similaridade vinda das triplas, aparentemente ele estava indexado de forma errada

* [Commit - index similaridade](https://github.com/MLRG-CEFET-RJ/plagon/commit/f876fbb7f9073d6b72f361ad60b48d94532f4c53)
 