O processo de treinamento da rede conseguiu alcançar resultados, contudo ainda existem pendências para conseguirmos utilizar o modelo com a cplex. Algumas dúvidas são:

* Como funciona a predição da distância durante a execução do script? - Aparentemente deveria gerar um valor de distância nos grafos para cada aresta, mas no momento são gerado dois valores.

* Como executar a Cplex? - deve ser explorada essa parte e executada na máquina do CEFET, a Antaris.

* Como integrar isso ao software de interface desenvolvido em Next.js? - será preciso arrumar uma maneira de ler o modelo dentro do sistema desenvolvido, contudo ainda não existe um backend para ele e deverá ser desenvolvido.