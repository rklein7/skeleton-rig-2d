# 🦴 2D Skeleton Rig — Unity

> Protótipo desenvolvido para a disciplina **Tecnologias Emergentes (2026.1)** — Avaliação Game Engine  
> Instituição: ATITUS Educação | Professor: Fernando P. Pinheiro

---

## 👥 Integrantes

- Rafael Augusto Klein - 1134873
- Eduardo Sichelero - 1134933
- Vitor Quadros - 1134821

---

## 📌 Sobre o Recurso

O **2D Skeleton Rig** (ou Animação Esqueletal 2D) é um recurso da Unity que permite criar um esqueleto de ossos (*bones*) dentro de um sprite 2D e animá-lo diretamente no editor, sem necessidade de software externo.

Ao invés de trocar frames manualmente (animação frame a frame), o esqueleto deforma o sprite de forma orgânica, permitindo animações fluidas com menos trabalho e mais flexibilidade.

### Como funciona:
1. O sprite é importado e aberto no **Skinning Editor**
2. Ossos são criados e posicionados sobre as partes do personagem
3. Os **pesos (weights)** definem o quanto cada osso influencia cada região do sprite
4. As animações são criadas no **Animator**, movendo os ossos ao longo do tempo
5. O **Animator Controller** gerencia as transições entre os estados de animação

---

## 🎮 Protótipo

Uma cena de plataforma 2D simples demonstrando o recurso em funcionamento, com:

- Personagem **Fei** com Skeleton Rig completo (ossos para cabeça, tronco, braços, pernas e acessórios)
- Animações de **Idle** e **Corrida** conectadas ao movimento do jogador
- Física com **pulo** funcional em múltiplas plataformas
- Cenário com fundo animado do pacote Sunny Land

### Controles:
| Tecla | Ação |
|-------|------|
| `A` / `←` | Mover para a esquerda |
| `D` / `→` | Mover para a direita |
| `Espaço` | Pular |

---

## 🕹️ Exemplos de Jogos que utilizam o recurso

### Indie
- **Hollow Knight** (Team Cherry) — personagens e inimigos animados com skeleton rig 2D
- **Cuphead** (Studio MDHR) — combinação de animação frame a frame com técnicas de rig

### AAA / AA
- **Rayman Origins / Legends** (Ubisoft) — referência clássica de animação 2D com esqueleto
- **Octopath Traveler** (Square Enix) — personagens pixel art com rig para movimentação fluida

---

## 🛠️ Tecnologias Utilizadas

- **Unity 6** (6000.3.x)
- **2D Animation Package** (v13.0.4)
- **Skinning Editor** — criação e edição dos ossos
- **Animator Controller** — gerenciamento de estados de animação
- **Sunny Land** — asset gratuito da Unity Asset Store (por Ansimuz)
- **C#** — script de movimentação do jogador

---

## 📂 Como executar o projeto

1. Clone o repositório:
```bash
git clone https://github.com/rklein7/skeleton-rig-2d.git
```
2. Abra o projeto no **Unity Hub** com Unity 6 ou superior
3. Abra a cena principal em `Assets/Scenes/SampleScene`
4. Clique em **Play ▶️**

---

## 📁 Estrutura do Projeto

```
Assets/
├── Samples/
│   └── 2D Animation/
│       └── 13.0.4/
│           └── Samples/
│               └── 3 Character/     # Personagem Fei com rig completo
├── Scripts/
│   └── PlayerController.cs          # Script de movimentação
├── SunnyLand Artwork/               # Assets de cenário
└── Scenes/
    └── SampleScene                  # Cena principal do protótipo
```