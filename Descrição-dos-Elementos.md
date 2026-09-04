# Descrição dos Elementos

| Elemento | Descrição |
|---|---|
| Carro | Personagem controlado pelo jogador |
| Pista | Local onde o carro se movimenta |
| Barril | Obstáculo que causa colisão |
| Caixa | Obstáculo presente na pista |
| Cone | Obstáculo que pode ser atingido |
| Pneu | Obstáculo presente na pista |
| Outros carros | Carros que dificultam o percurso |
| Portal | Objetivo final da fase |
| HUD | Mostra velocidade, tempo e energia |

## Requisitos Técnicos

### Teclado e Mouse

O teclado será utilizado para controlar o carro. O mouse poderá ser utilizado para controlar a câmera.

### Colisões

Serão utilizadas para detectar quando o carro bate nos obstáculos.

### Física

Será utilizada para movimentar o carro e fazer os obstáculos reagirem às colisões.

### Junções

Serão utilizadas para conectar as rodas ao carro.

### Raycast

Será utilizado para detectar obstáculos e verificar o contato das rodas com a pista.

### Iluminação

Será utilizada para iluminar a pista e destacar o portal temporal.

### Orientação a Objetos

O jogo será dividido em classes, como:

- Carro;
- Obstáculo;
- Portal;
- HUD;
- GameManager.
