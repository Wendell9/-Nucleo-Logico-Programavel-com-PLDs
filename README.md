# Núcleo Lógico Programável com PLDs (Logisim)

Este projeto implementa um núcleo lógico programável em **Logisim** utilizando exclusivamente **PLDs (Programable Logic Devices)**, conforme especificações fornecidas no enunciado do exercício.

## 🧩 Descrição do Projeto

- **Entradas**: 10 sinais binários (`A, B, C, D, E, F, G, H, I, J`).
- **Saídas**: 20 sinais binários (`O1` a `O20`).
- **Tecnologia**: Cada saída `Ox` foi implementada em um **PLD diferente**, representando um bloco lógico independente.
- **Operações utilizadas**:
  - `·` = AND  
  - `+` = OR  
  - `X` = NOT  
  - `⊕` = XOR  

### 📝 Estrutura de PLDs

Cada função de saída (`O1` a `O20`) foi mapeada em **um PLD separado**.  
Isso permite:
- Que cada PLD seja programado de forma independente com sua função booleana;
- Que as saídas de um PLD sejam utilizadas como **entradas de outros PLDs** (cruzamento de PLDs), conforme exigido pelas funções compostas;
- Que o núcleo lógico seja modular, facilitando testes, manutenção e futuras alterações.

As funções booleanas implementadas seguem a especificação do exercício:

<img width="370" height="807" alt="{76C5FACF-75BD-45CD-8044-1019DACC1D72}" src="https://github.com/user-attachments/assets/cd88baf1-9076-4d2d-a762-1a9902959af7" />


## 🔧 Como Abrir o Projeto

1. Baixe e instale o [Logisim Evolution](https://github.com/logisim-evolution/logisim-evolution/releases).
2. Clone este repositório ou baixe o arquivo `.zip`.
3. Abra o arquivo `Desafio.circ` no Logisim.
4. Simule as entradas `A` a `J` para visualizar as saídas `O1` a `O20` no arquivo main.

## 📸 Imagens do Projeto

## main.circ
<img width="712" height="860" alt="{A8E0DD38-6F75-4853-A05D-D2719237F80B}" src="https://github.com/user-attachments/assets/73c7cf2d-8399-47da-bfc0-7655eae84780" />

## PLD saída O1
<img width="591" height="365" alt="{60755151-19CB-4147-AF83-3635C1BE9BA4}" src="https://github.com/user-attachments/assets/3fb3698d-fc73-4580-8bd1-b303345fcc76" />


## 📚 Referência

> QUESTÃO – Núcleo Lógico Programável com PLDs. [S. l.]: [s. n.], 2025. 1 p. Disponível em: arquivo **03_PLDs_LOGISIM_5.pdf**.  

*(Formato ABNT adaptado para documento digital fornecido pelo professor)*

## 🧑‍🎓 Autor

Trabalho desenvolvido para a disciplina de **Engenharia da Computação**.  
Instituição: *Faculdade Engenheiro Salvador Arena*.  
