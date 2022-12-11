A inclusão do Universal Sentence Encoder foi realizada no início do fluxo do tratamento de dados, como uma forma de atualizar e melhorar a criação dos vetores multidimensionais que armazenam as informações das sentenças de cada artigo. 

Então, foi retirado do processo na etapa de vetorização ([gen_stvecs_for_docs.py](https://github.com/MLRG-CEFET-RJ/plagon/wiki/gen_stvecs_for_docs)) o skip-thoughts do pytorch, que antes realizava essa tarefa de vetorização, e adicionado a nova ferramenta do tensorflow, o Universal Sentence Encoder.

* [Skipthoughts](https://pypi.org/project/skipthoughts/) - documentação do skipthoughts
* [Universal Sentence Encoder](https://www.tensorflow.org/hub/tutorials/semantic_similarity_with_tf_hub_universal_encoder) - documentação do Universal Sentence Encoder

