# 📘 RDPQuest — Wiki

RDPQuest (Rogue de Prompt) é um RPG de terminal em C, com foco em batalhas por turnos, exploração de masmorras e progressão de personagem.

---

## 🧙‍♂️ Visão Geral

- **Gênero:** RPG por turnos
- **Interface:** Terminal (CLI)
- **Linguagem:** C
- **Plataformas:** Windows
- **Instalação:** `Arquivos de Programas (x86)/RDPQuest/`
- **Executável:** `RDPQuest/game/RDPQuest.exe`
- **Saves:** `RDPQuest/game/saves/`

---

## 🧝‍♀️ Classes Jogáveis

| Classe     | Vida   | Dano  | Defesa |
|------------|--------|-------|--------|
| Guerreiro  | 120    | 20    | 15     |
| Mago       | 80     | 30    | 5      |
| Arqueiro   | 100    | 25    | 10     |
| Paladino   | 130    | 18    | 20     |
| Bárbaro    | 160    | 28    | 12     |
| Ladino     | 90     | 22    | 8      |

---

## 👹 Inimigos Atuais

| Inimigo             | Vida | Dano | Defesa | Chance de Aparição (%) |
|---------------------|------|------|--------|--------------------------|
| Esqueleto           | 50   | 10   | 5      | 25%                      |
| Esqueleto Guerreiro | 80   | 15   | 8      | 15%                      |
| Orc                 | 120  | 20   | 10     | 20%                      |
| Chefe Orc           | 200  | 30   | 15     | 5%                       |
| Goblin              | 40   | 12   | 4      | 25%                      |
| Goblin Chefe        | 90   | 18   | 6      | 10%                      |
| Slime               | 30   | 8    | 2      | 30%                      |
| Slime Rei           | 150  | 18   | 10     | 5%                       |
| Dragão Jovem        | 300  | 40   | 20     | 3%                       |
| Dragão Ancião       | 600  | 70   | 35     | 1%                       |
| Demônio             | 100  | 25   | 10     | 7%                       |
| Lorde Demônio       | 500  | 50   | 25     | 0.5%                     |

---

## ⚔️ Sistema de Batalha

- **Modo atual:** apenas "Atacar" ou "Correr"
- **Futuras adições:**
  - Defesa
  - Uso de itens
  - Eventos aleatórios
  - Sistema completo de turnos e habilidades

---

## 🏰 Masmorras

- Cada masmorra tem **5 andares**
- Cada andar contém **um inimigo diferente**
- Inimigos ficam **mais fortes a cada andar**
- **Recompensas maiores** ao final

---

## 💾 Sistema de Save

- Os dados são salvos em:
  - `RDPQuest_Files/rdp/game/saves/`
- Informações salvas:
  - Nome do personagem
  - Classe
  - Vida
  - Dano
  - Defesa
  - Nível (futuramente)
  - XP (futuramente)
  - Inventário (futuramente)

---

## 🎒 Inventário & Loot

> Ainda **não implementado**, mas está planejado com:
- Itens utilizáveis (poções, buffs)
- Sistema de loot após batalhas
- Equipamentos (com buffs)

---

## 🌟 Funcionalidades Atuais

- Criar novo save
- Carregar save existente
- Procurar inimigos e batalhar
- Desafiar masmorras
- Ver status do personagem

---

## 🛠️ Funcionalidades Futuras

- Sistema de XP e Nível
- Inventário e loots
- Mais opções de batalha
- Árvores de habilidade
- Eventos randômicos
- Itens raros e equipáveis
- Lojas e NPCs

---