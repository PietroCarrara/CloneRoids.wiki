## Básicos

![Básicos](http://i.imgur.com/ZMKKVcj.png)

A máquina tem dois tipos de sensor:
- Positivo (verde)
- Negativo (vermelho)

Um sensor verifica a presença de asteróides na sua localização, e dispara uma ação com uma tecla quando vê um.

Se o sensor é positivo, ele segura uma tecla.

Se ele é negativo, ele solta uma tecla.

## Gerações
Quando o número de espécies chega ao limite, é feita a seleção dos dois indivíduos com mais pontos, onde
```
pontos = AsteróidesDestruídos * 5 + SegundosDeVida
```
Desses indivíduos, são gerados vários filhos, através da combinação de características de ambos. Cada indivíduio gerado também possui uma chance de gerar mutações aleatórias, deixando o processo mais dinâmico.