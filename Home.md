## Básicos

![Básicos](http://i.imgur.com/ZMKKVcj.png)

A máquina tem dois tipos de sensor:
- Positivo (verde)
- Negativo (vermelho)

Um sensor verifica a presença de asteróides na sua localização, e dispara uma ação com uma tecla quando vê um.

Se o sensor é positivo, ele segura uma tecla.

Se ele é negativo, ele solta uma tecla.

## Gerações
Quando o número de espécies chega ao limite, é feita a seleção do indivíduo com mais pontos, onde
```
pontos = AsteróidesDestruídos * 20 + SegundosDeVida
```
Desse indivíduo, são n filhos, sendo que o nth filho compartilha n - nth características com o pai (o primeiro é um clone idêntico, e o último é um indivíduo totalmente novo)